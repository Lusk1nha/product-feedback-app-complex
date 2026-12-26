# Product Feedback Platform

A product feedback platform built as a modular monolith with **NestJS**,
**Clean Architecture**, and **DDD (Domain-Driven Design)**, plus a React
frontend and an Elixir/Phoenix realtime service.

## Architecture

The API is organized in decoupled modules with clear layer boundaries:

- **Domain** — pure entities, value objects, and business rules, with no
  framework dependencies
- **Application** — use cases that orchestrate the logic
- **Infrastructure** — concrete implementations (database, hashing, adapters)
- **Interface** — controllers, DTOs, and presenters

Design decisions worth noting:

- **Identity separation** — the `User` entity (who you are) is separate from
  `Account` (how you sign in), preparing the model for multiple providers
  (password, Google, GitHub) on the same account
- **Typed domain errors** — business errors such as `UserAlreadyExistsError`
  are translated by a global exception filter into the correct HTTP status
  codes, keeping use cases agnostic of the web layer
- **Token security** — short-lived access tokens and long-lived refresh
  tokens delivered via HttpOnly cookies, so tokens are never exposed to
  `localStorage` (XSS mitigation), with Helmet and CORS configured for
  production

## Stack

| App | Stack |
| --- | --- |
| `apps/api` | NestJS 11, TypeScript, PostgreSQL, Drizzle ORM, Zod, class-validator, Scalar (OpenAPI docs), Jest + Supertest |
| `apps/frontend` | Vite, React, TypeScript, Playwright (E2E) |
| `apps/realtime` | Elixir, Phoenix, PostgreSQL, ExUnit |

Everything runs with Docker and Docker Compose.

## Running locally

Prerequisites: Node.js 20+, pnpm, and Docker.

```bash
# Install dependencies
pnpm install

# Configure environment variables
cp .env.example .env

# Start PostgreSQL
docker-compose up -d

# Generate and apply database migrations
pnpm db:generate
pnpm db:migrate

# Start the API in watch mode
pnpm start:dev
```

API documentation is available at `http://localhost:3000/docs`.

Key environment variables:

```ini
NODE_ENV=development
PORT=3000
FRONTEND_URL=http://localhost:3000
DATABASE_URL=postgresql://user:password@localhost:5432/database
JWT_ACCESS_SECRET=<strong-random-string>
JWT_REFRESH_SECRET=<strong-random-string>
JWT_ACCESS_TTL="15m"
JWT_REFRESH_TTL="7d"
```

## Tests

```bash
# Unit tests (business logic in isolation, with mocks)
pnpm test

# End-to-end tests (full flow: controller -> use case -> database)
# Requires a configured .env.test
pnpm test:e2e
```

## Project structure

```text
apps/
├── api/          # NestJS API (modular monolith)
│   └── src/
│       ├── modules/
│       │   └── iam/            # Identity & Access Management
│       │       ├── application/    # Use cases
│       │       ├── domain/         # Entities and domain errors
│       │       ├── infrastructure/ # Database implementation (Drizzle)
│       │       └── interface/      # Controllers and DTOs
│       └── shared/             # Shared kernel (base classes, global config)
├── frontend/     # React + Vite web app
└── realtime/     # Elixir/Phoenix realtime service
```
