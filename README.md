# Real-time Flight Reservation

[![CI](https://github.com/Jefersson7/realtime-flight-reservation/actions/workflows/ci.yml/badge.svg)](https://github.com/Jefersson7/realtime-flight-reservation/actions/workflows/ci.yml)

A full-stack demo of an airline seat reservation system where seat availability and flight status
update in real time for every connected client. The core problem is preventing double booking while
multiple passengers compete for the same seat.

Built with **NestJS**, **PostgreSQL**, **Redis**, **Socket.io** and **React**.

## Overview

Passengers can search flights, open a live seat map, temporarily lock a seat while they complete a
fictitious payment, and confirm the booking. Every other passenger viewing the same flight sees the
seat blocked or occupied immediately, without refreshing the page.

The interesting part is not the CRUD: it is the concurrency model behind the seat map.

- Temporary locks live in Redis with a 10-minute TTL.
- Permanent occupancy lives in PostgreSQL.
- A confirmation is protected by both a Redis ownership check and a PostgreSQL transaction with a
  row-level lock.
- The same stable client identity survives socket reconnections, so a network blip does not steal a
  reservation.

## Features

1. **Flight search and filtering** — search by origin, destination and date. Flight status changes
   (scheduled, delayed, cancelled, sold out) are pushed to every connected client.
2. **Temporary seat locking** — selecting a seat locks it for 10 minutes and broadcasts the change to
   everyone viewing that flight.
3. **Booking confirmation** — the seat becomes permanently `OCCUPIED`, a PNR is generated, and the
   change is broadcast globally for that flight.
4. **Live flight dashboard** — real-time counts of available, temporarily blocked and occupied seats,
   plus an occupancy bar.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | NestJS 10, TypeScript |
| Persistence | PostgreSQL 16, TypeORM |
| Temporary locks | Redis 7, `ioredis` |
| Real-time | Socket.io, `@nestjs/websockets` |
| Frontend | React 18, TypeScript, Vite 5 |
| Infrastructure | Docker, Docker Compose |
| Testing | Jest, ts-jest |

## Architecture

The backend is a **modular monolith** with one module per business capability:

- `flights` — search and flight status changes.
- `seats` — seat map, temporary locks and seat state transitions.
- `bookings` — booking confirmation and PNR generation.
- `realtime` — the Socket.io gateway and the notification port.
- `redis`, `config`, `common` — infrastructure concerns.

Inside the business modules the code follows a **hexagonal-lite** approach: ports and adapters are
used only at volatile boundaries (persistence writes, the Redis lock and real-time notification).
Read-only endpoints talk to a simple service or repository directly, without ceremony. The rationale
and trade-offs are documented in [`docs/architecture.md`](docs/architecture.md).

Shared contracts live in `shared/` (`dto`, `enums`, `events`) and are imported by both applications
through the `@shared/*` path alias, so the HTTP and WebSocket payloads cannot silently drift apart.

```text
Browser (React + Vite)
  ├── REST /api ──────> NestJS controllers
  │                          └── use cases ──> PostgreSQL (TypeORM)
  └── Socket.io ──────> RealtimeGateway
                             ├── Redis locks (SET NX EX, TTL 600s)
                             └── rooms: flight:{flightId}
```

### Module dependency direction

Domain modules depend on the `REALTIME_NOTIFIER` port, never on the concrete gateway. The gateway is
also the WebSocket entry point for `seat:block` and `seat:release`, so it invokes the seat use cases
directly. That is a documented exception: the gateway acts as a transport controller, the same way an
HTTP controller would. See ADR-003 in [`docs/architecture.md`](docs/architecture.md).

## Concurrency and Real-time Design

### Two layers of seat state

- **PostgreSQL** stores the durable state: a seat is either `AVAILABLE` or `OCCUPIED`.
- **Redis** stores the ephemeral overlay: a seat can be temporarily `BLOCKED` while a passenger is
  paying.

The seat map returned by `GET /api/flights/:flightId/seats` merges both sources. The client never
writes the `BLOCKED` state to the database.

### Lock acquisition

A lock is a single atomic Redis command:

```text
SET seat:block:<seatId> <clientId> EX 600 NX
```

`NX` guarantees that only the first caller wins. The value is a stable per-tab `clientId` stored in
`sessionStorage`, not the socket id. Socket ids change on every reconnection; the reservation must
not. Two tabs get different identities, so they cannot impersonate each other.

### Release and expiry

Releasing a lock uses a compare-and-delete Lua script, so a client can only release a lock it
currently owns. When the TTL expires, the gateway's in-process timer releases the lock and broadcasts
`seat:released` to the flight room. The frontend also has a local safety net: when the countdown
reaches zero it frees the seat in its own view even if the broadcast was missed.

### Moving a reservation

Switching seats is **block-first, release-after**: the client blocks the new seat and only releases
the old one if the new block succeeded. If another passenger wins the race for the new seat, the
original reservation is kept. The user never ends up with zero seats.

### Confirmation

`POST /api/bookings/confirm` checks that the caller still owns the Redis lock, then runs a PostgreSQL
transaction that:

1. row-locks the seat (`pessimistic_write`),
2. verifies it is not already occupied,
3. inserts the booking with a generated PNR,
4. flips the seat to `OCCUPIED`.

The Redis key is then removed and `seat:occupied` is broadcast to the flight room. The Redis lock and
the database transaction are two independent guards: the first serializes temporary reservations, the
second closes the race window at the exact moment a lock expires. Releasing the Redis key after the
transaction is best-effort: a Redis failure is logged and does not fail a booking that is already
durable.

### PNR generation and retry

A PNR is a six-character code drawn from a 32-symbol alphabet and stored under a global unique
constraint. A collision raises SQLSTATE `23505`, and PostgreSQL responds by aborting the current
transaction. Retrying the insert inside that same transaction would therefore fail with `25P02`
("current transaction is aborted"), which is why the retry wraps the **entire** transaction instead.

Each attempt opens a fresh transaction, generates a new PNR and re-acquires the seat row lock. The
loop is bounded to five attempts, and only unique violations are retried; any other failure —
including the occupied-seat conflict — surfaces immediately. Savepoints or
`INSERT ... ON CONFLICT DO NOTHING` could keep the original transaction alive, but they add
driver-specific SQL for a low-probability case. Restarting a short, database-only transaction is
simpler and equally correct.

### Reconnection

After a socket reconnect, `useSeatMap` rejoins the flight room and refetches the seat map. The
remaining countdown is reconstructed from the TTL still present in Redis, and the seat remains
"blocked by me" because ownership is tied to `clientId`, not to the connection.

### Single-instance scope

Socket.io runs inside the NestJS process, without an external broker. The auto-release timer is also
in-process. This is intentional for a single-instance demo. Scaling horizontally would require the
Socket.io Redis adapter and moving the expiry driver out of the process. See ADR-002 and the
limitations section.

## Getting Started

### With Docker (recommended)

Requirements: Docker Engine or Docker Desktop, and free ports `3000`, `5173`, `5432` and `6379`.

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
docker compose up --build
```

- Frontend: <http://localhost:5173>
- Backend API: <http://localhost:3000/api>

On first boot, sample flights and a seat map are seeded automatically outside production. The
seeders skip execution when `NODE_ENV=production`.

### Without Docker

Requirements: Node.js 20+, PostgreSQL 16 and Redis 7 running locally (or reachable through the
configured host/port).

```bash
# Terminal 1 — backend
cd backend
cp .env.example .env
npm install
npm run start:dev

# Terminal 2 — frontend
cd frontend
cp .env.example .env
npm install
npm run dev
```

## Environment Variables

### Backend (`backend/.env`)

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `3000` | HTTP and WebSocket port |
| `FRONTEND_URL` | `http://localhost:5173` | Allowed CORS origin for HTTP and Socket.io |
| `DB_HOST` | `localhost` | PostgreSQL host |
| `DB_PORT` | `5432` | PostgreSQL port |
| `DB_USER` | `postgres` | PostgreSQL user |
| `DB_PASSWORD` | `postgres` | PostgreSQL password |
| `DB_NAME` | `airline_realtime` | PostgreSQL database |
| `REDIS_HOST` | `localhost` | Redis host |
| `REDIS_PORT` | `6379` | Redis port |

### Frontend (`frontend/.env`)

| Variable | Example | Purpose |
|---|---|---|
| `VITE_API_URL` | `http://localhost:3000/api` | Base URL for REST calls |
| `VITE_WS_URL` | `http://localhost:3000` | Socket.io server URL |

Vite injects `VITE_*` variables at build time. Changing them requires a rebuild or a dev-server
restart.

## API and Socket Events

All HTTP routes are prefixed with `/api`.

### REST

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/flights` | Search flights. Optional `origin`, `destination` and `date` filters |
| `PATCH` | `/api/flights/:id/status` | Demo endpoint to change a flight's status |
| `GET` | `/api/flights/:flightId/seats` | Seat map merged with the Redis lock overlay |
| `POST` | `/api/bookings/confirm` | Confirm a booking for the seat currently locked by the caller |

### Socket.io

| Event | Direction | Description |
|---|---|---|
| `flight:join` | client → server | Join the room `flight:{flightId}` |
| `flight:leave` | client → server | Leave the flight room |
| `seat:block` | client → server | Acquire a temporary lock (ack includes `expiresAt`) |
| `seat:release` | client → server | Release a lock owned by the caller (ack) |
| `seat:blocked` | server → room | A seat was temporarily locked |
| `seat:released` | server → room | A seat lock expired or was released |
| `seat:occupied` | server → room | A booking was confirmed and the seat is now permanent |
| `flight:status_changed` | server → all | A flight changed status |

## Testing

Backend:

```bash
cd backend
npm test
npx tsc --noEmit -p tsconfig.build.json
```

Frontend:

```bash
cd frontend
npm run build
```

The backend currently has **22 unit tests across 6 suites**, covering:

- flight search filters and flight mapping;
- flight status updates and notification;
- seat blocking and release use cases;
- booking confirmation rules (ownership, occupied seat, expired lock, Redis failure during release);
- flight DTO mapping.

There are no frontend unit tests or automated end-to-end tests yet. The manual flow is: search a
flight, open the seat map in two browser tabs, block a seat in one, confirm it, and watch the other
tab update.

## Project Structure

```text
.
├── backend/                  NestJS API and WebSocket gateway
│   └── src/
│       ├── flights/          search, status updates
│       ├── seats/            seat map, Redis locks, use cases
│       ├── bookings/         confirmation, PNR, transaction
│       ├── realtime/         Socket.io gateway and notifier port
│       ├── redis/            Redis client provider
│       ├── common/           global exception filter
│       └── config/           database and Redis configuration
├── frontend/                 React + Vite application
│   └── src/
│       ├── pages/            search, seats, checkout, confirmation, dashboard
│       ├── components/       flight list, search form, seat map
│       ├── hooks/            seat map state, countdown, socket status
│       ├── api/              typed HTTP client
│       └── lib/              socket singleton and stable client identity
├── shared/                   DTOs, enums and event contracts
├── docs/
│   ├── architecture.md       architecture decisions and trade-offs
│   └── ia.md                 transparent AI usage log
├── assets/                   architecture diagram
├── docker-compose.yml
└── README.md
```

## Design Decisions

| Decision | Rationale |
|---|---|
| **Modular monolith** | Enough structure for the scope without the operational cost of microservices or an external broker. |
| **Hexagonal-lite** | Ports only where they add value: persistence writes, the Redis lock and real-time notifications. |
| **Redis for temporary locks** | `SET NX EX` is atomic, cheap and naturally expires a reservation after 10 minutes. |
| **PostgreSQL for durable state** | Bookings and permanent seat occupancy need transactions and durable storage. |
| **Stable `clientId` instead of socket id** | A reconnection creates a new socket but must not lose the reservation. |
| **Block-first seat switching** | Prevents the user from ending up with zero seats when another passenger wins the race. |
| **PNR retry around the transaction** | PostgreSQL aborts a transaction after a unique violation, so every retry must start from a clean transaction. |
| **In-process Socket.io** | Simplest correct design for a single-instance demo; documented scaling path if needed. |
| **Shared contracts in `shared/`** | One source of truth for HTTP DTOs, enums and WebSocket payloads. |

The full ADRs and their trade-offs are in [`docs/architecture.md`](docs/architecture.md) (in
Spanish).

## Known Limitations and Next Steps

These are deliberate scope boundaries, not hidden gaps:

- **Single instance only.** Socket.io and the auto-release timer run inside one NestJS process. A
  restart loses pending timers; the Redis TTL and the client-side safety net recover the state.
- **No authentication or authorization.** The flight status endpoint and the dashboard are open. This
  is a demo, not a production booking system.
- **No database migrations.** TypeORM `synchronize` is enabled outside production. A production
  deployment would need migrations and a controlled seed strategy.
- **No frontend tests, E2E suite or concurrency integration test yet.** The double-booking guard is
  implemented and unit-tested at the use-case level, but not exercised by an automated race test. The
  PNR retry path also needs a real PostgreSQL instance to be tested end to end.
- **No WebSocket payload validation.** HTTP payloads are validated with `class-validator`; Socket.io
  payloads are currently trusted.
- **Flight status is not enforced when blocking or confirming.** The UI disables unavailable flights,
  but the API does not reject a seat operation on a cancelled flight.
- **No observability beyond application logs.** No health endpoint, metrics or distributed traces.
- **In-memory frontend navigation.** Screens are switched in React state, without URLs or deep links.

Planned next steps, in order of value:

1. An integration test that confirms the same seat from two requests in parallel and asserts that
   exactly one succeeds.
2. Frontend tests for the seat map, countdown and checkout flow.
3. Deploy a live demo with managed PostgreSQL and Redis.
4. Add migrations, a seed command and a health endpoint.
5. Add authentication and an admin role for the dashboard and status endpoint.
6. Validate WebSocket payloads and re-check flight availability server-side.

## AI Usage

AI tools were used during design, implementation and review. The prompts, decisions and corrections
are documented transparently in [`docs/ia.md`](docs/ia.md) (in Spanish).

## License

MIT. See [`LICENSE`](LICENSE).
