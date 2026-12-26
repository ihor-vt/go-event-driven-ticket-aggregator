# Go Event-Driven Ticket Aggregator

Production style **event-driven ticket booking and fulfillment service** built in Go.

## Problem Solved

Handles high-reliability ticket bookings, confirmations, cancellations, and refunds across multiple unreliable external services (payments, receipts, ticket printing, spreadsheets, venue APIs) without losing events, double-processing webhooks, or coupling HTTP latency to downstream failures.

## Architecture

- **Event-Driven Architecture & CQRS**: Decoupled Event Bus, Command Bus, and a dedicated eventually-consistent operational read model (`ops` bookings projection) using Watermill.
- **Transactional Outbox Pattern**: Persists domain state and outgoing events atomically in PostgreSQL, then reliably forwards them to Redis Streams.
- **Resilience & Observability**: Exponential backoff retries, panic recovery middleware, idempotent message/webhook handling, end-to-end `Correlation-ID` propagation, structured `slog` logging, and graceful shutdown via `errgroup`.
- **Testable Design**: External integrations abstracted behind interfaces (`adapters/`) with stubs for fast, deterministic component tests.

## Tech Stack

- **Language & HTTP**: Go 1.24, Echo v4
- **Messaging & CQRS**: Watermill, Redis Streams (`go-redis`)
- **Database**: PostgreSQL 17, `sqlx`
- **Testing & Infra**: `testify` (component & repository tests), Docker Compose

## Quick Start

### 1. Start Dependencies

```bash
docker compose up -d
```

Starts PostgreSQL (`5432`), Redis (`6379`), and the external services Gateway (`8888`).

### 2. Run the Service

```bash
export POSTGRES_URL="postgres://user:password@localhost:5432/db?sslmode=disable"
export REDIS_ADDR="localhost:6379"
export GATEWAY_ADDR="http://localhost:8888"

go run .
```

The HTTP API listens on `:8080` (`GET /health`, `POST /shows`, `POST /book-tickets`, `POST /tickets-status`, `GET /tickets`, `PUT /ticket-refund/:ticket_id`, `GET /ops/bookings`).

### 3. Run Tests

```bash
POSTGRES_URL="postgres://user:password@localhost:5432/db?sslmode=disable" \
REDIS_ADDR="localhost:6379" \
go test ./...
```
