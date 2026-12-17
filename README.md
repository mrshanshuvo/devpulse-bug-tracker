# DevPulse — Bug & Issue Tracker API

TypeScript + Express 5 + PostgreSQL REST API for issue tracking with role-based access control (`contributor` and `maintainer`), JWT access/refresh token authentication, and Vercel serverless support.

## Table of Contents

- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Architecture & Database Schema](#architecture--database-schema)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [API Endpoints](#api-endpoints)
- [Known Limitations](#known-limitations)

## Key Features

- **Authentication & Token Refresh** (`src/modules/auth/`): Signup with `bcryptjs` password hashing, login issuing a JSON `accessToken` and an `httpOnly` `sameSite: "strict"` `refreshToken` cookie, and token refresh via `POST /api/auth/refresh-token`.
- **Role-Based Access Control** (`src/middleware/auth.ts`): `auth(...roles)` verifies `Authorization: Bearer <token>` against `JWT_ACCESS_SECRET` and enforces `contributor` / `maintainer` permissions.
- **Issues CRUD & Filtering** (`src/modules/issues/`): Create `bug` or `feature_request` issues (minimum 20-character description), filter by `type` and `status` (`open | in_progress | resolved`), sort by `newest | oldest`, and enforce ownership/status rules on `PATCH` (contributors can only edit their own `open` issues; maintainers can edit or delete any issue).
- **Auto-Initialized Schema** (`src/db/index.ts`): `initDB()` creates `users` and `issues` tables on startup using raw `pg` `Pool` queries.
- **Request Logging & Error Handling**: `src/middleware/logger.ts` logs requests to stdout and `logs.txt`; `src/middleware/globalErrorHandler.ts` standardizes error responses.

## Technology Stack

| Layer | Technology |
| --- | --- |
| **Runtime & Language** | Node.js (ESM), TypeScript 6 (`tsx` in dev) |
| **Framework** | Express 5 (`express@5.2.1`), `cors`, `cookie-parser`, `http-status-codes` |
| **Database** | PostgreSQL (`pg` `Pool`, raw SQL) |
| **Auth** | `jsonwebtoken`, `bcryptjs` |
| **Deployment** | Vercel Serverless (`vercel.json` -> `api/index.ts`) |

## Architecture & Database Schema

```mermaid
flowchart LR
    Client["Client (localhost:3000)"] --> Express["Express 5 (src/app.ts)"]
    Express --> Auth["/api/auth (signup, login, refresh-token)"]
    Express --> Issues["/api/issues (CRUD + filter/sort)"]
    Auth --> PG[("PostgreSQL (pg Pool)")]
    Issues --> PG
```

### Tables (`src/db/index.ts`)

- **`users`**: `id`, `name`, `email` (unique), `password`, `role` (`'contributor' | 'maintainer'`), `created_at`, `updated_at`.
- **`issues`**: `id`, `title`, `description` (`>= 20` chars), `type` (`'bug' | 'feature_request'`), `status` (`'open' | 'in_progress' | 'resolved'`), `reporter_id` (FK -> `users.id`), `created_at`, `updated_at`.

## Repository Structure

```text
.
├── api/
│   └── index.ts                  # Vercel serverless entrypoint (initDB + app)
├── src/
│   ├── app.ts                    # Express middleware, CORS, and route mounts
│   ├── server.ts                 # Local server entrypoint
│   ├── config/index.ts           # Environment variable loader
│   ├── db/index.ts               # pg Pool and initDB() schema setup
│   ├── middleware/               # auth, logger, globalErrorHandler
│   └── modules/
│       ├── auth/                 # signup, login, refresh-token
│       └── issues/               # issue CRUD, filtering, and role checks
├── vercel.json                   # Vercel rewrite to api/index.ts
└── .env.example
```

## Prerequisites

- **Node.js** `20+`
- **PostgreSQL** database

## Installation & Setup

```bash
git clone https://github.com/mrshanshuvo/devpulse-bug-tracker.git
cd devpulse-bug-tracker
cp .env.example .env
npm install
npm run dev
```

## Environment Variables

Defined in `.env.example` and `src/config/index.ts`:

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `CONNECTIONSTRING` | Yes | — | PostgreSQL connection string |
| `PORT` | No | `5000` | HTTP server port |
| `JWT_ACCESS_SECRET` | Yes | — | Secret for signing access tokens |
| `JWT_REFRESH_SECRET` | Yes | — | Secret for signing refresh tokens |
| `JWT_ACCESS_EXPIRATION` | No | `15m` | Access token lifetime |
| `JWT_REFRESH_EXPIRATION` | No | `7d` | Refresh token lifetime |
| `NODE_ENV` | No | `development` | Runtime environment (`development` / `production`) |

## Available Scripts

| Script | Command | Description |
| --- | --- | --- |
| `dev` | `tsx watch src/server.ts` | Start local development server with watch mode |
| `build` | `tsc` | Compile TypeScript to `dist/` |
| `start` | `node dist/src/server.js` | Run compiled production build |
| `test` | — | Placeholder (no automated test suite implemented) |

## API Endpoints

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/api/auth/signup` | Public | Register a `contributor` or `maintainer` |
| `POST` | `/api/auth/login` | Public | Authenticate and receive `accessToken` + `refreshToken` cookie |
| `POST` | `/api/auth/refresh-token` | Cookie | Issue a new `accessToken` from `refreshToken` cookie |
| `POST` | `/api/issues` | `contributor`, `maintainer` | Create a `bug` or `feature_request` |
| `GET` | `/api/issues` | Public | List issues (`?type=`, `?status=`, `?sort=newest\|oldest`) |
| `GET` | `/api/issues/:id` | Public | Get a single issue with reporter details |
| `PATCH` | `/api/issues/:id` | `contributor`, `maintainer` | Update an issue (contributors: own `open` issues only) |
| `DELETE` | `/api/issues/:id` | `maintainer` | Delete an issue |

## Known Limitations

- CORS origin in `src/app.ts` is hardcoded to `http://localhost:3000`.
- `npm test` is unimplemented.
