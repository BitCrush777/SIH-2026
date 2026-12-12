# e-Maanak

**Legal metrology verification, offline field inspection, and public certificate authentication.**

Smart India Hackathon 2026 · Problem Statement **SIH26036**<br>
Ministry of Consumer Affairs, Food & Public Distribution · Department of Consumer Affairs

> Independent hackathon prototype. Not an official Government of India service.

![React](https://img.shields.io/badge/React-19.2-61DAFB?logo=react&logoColor=black)
![Express](https://img.shields.io/badge/Express-5.2-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-5.22-2D3748?logo=prisma&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8.2-646CFF?logo=vite&logoColor=white)

## Overview

e-Maanak digitises the verification lifecycle for commercial weighing and measuring instruments. An owner registers an instrument and submits it for inspection; a field officer records readings at rule-defined load points; the server evaluates every reading against a versioned maximum permissible error (MPE); and a passing inspection produces a printable certificate with a QR verification token.

The app has three authenticated portals (`OWNER`, `OFFICER`, `ADMIN`) and an unauthenticated certificate-check page. The field bench is built for poor connectivity: assignments, rules, drafts, and pending inspections live in IndexedDB, and reconnecting triggers an idempotent sync against the API.

The backend is an Express 5 + TypeScript API over PostgreSQL and Prisma. React 19 and Vite 8 provide the frontend, with a hand-written service worker and PWA manifest for offline shell caching.

## Key Features

- **Role-scoped portals.** Owners manage instrument inventory and applications and open their certificates; officers run the inspection bench and offline queue; admins see analytics, audit logs, calibration rules, users, and federation tools. Client route guards and API `authenticate` / `authorize` middleware both enforce the `OWNER`, `OFFICER`, and `ADMIN` roles.
- **Rule-driven MPE evaluation.** Four seeded instrument rule types cover Class II scales, platform scales, weighbridges, and dispensing pumps. The engine calculates `MPE = mpeMultiplier × verificationInterval`, records absolute and percentage error for every load point, and returns `PASS` only when every reading stays inside the rule's MPE and percentage limits.
- **Offline-first field bench.** The service worker caches the app shell, while IndexedDB stores assigned applications, verification rules, in-progress drafts, and the sync queue. Drafts save as readings are typed, connectivity is checked every 15 seconds, and queued inspections sync on the browser's `online` event or from a manual sync button.
- **Idempotent synchronisation.** Every inspection carries a unique `clientOperationId`. Retries return the existing record as `SYNCED_EXISTING` instead of creating a second certificate; the server also rejects stale rule versions and applications that already have a different completed inspection.
- **Certificate and QR lifecycle.** A passing inspection creates a `CERT-YYYY-XXXXXXXX` record with a random `qrToken`, valid for one year. The certificate is printable, the public `/verify/:token` page returns a sanitised record without authentication, public verification checks expiry on read, and revocation updates the certificate, instrument, owner notification, and audit log.
- **Field-ready interface.** A scanner modal simulates optical nameplate scanning and also accepts manual serial numbers, comparing the scan against the application with a `MATCH` / `MISMATCH` result. The UI also includes a connectivity beacon, notifications, responsive Tailwind layouts, and a PWA manifest.

## Tech Stack & Architecture

| Layer | Implementation |
| --- | --- |
| Frontend | React 19.2.8, React Router 7.18.3, Vite 8.2.2, Tailwind CSS 3.4.17 |
| UI utilities | lucide-react 1.43.0, qrcode.react 4.2.0, clsx, tailwind-merge |
| Backend | Node.js 22, Express 5.2.1, TypeScript 5.9.3 |
| Data | PostgreSQL, Prisma 5.22.0 |
| Auth | bcryptjs 3.0.3 and jsonwebtoken 9.0.3, with optional Supabase token validation |
| Offline | Custom service worker, IndexedDB, and a client-side sync engine |
| Deployment | Render blueprint (`render.yaml`) and Vercel multi-service configuration (`vercel.json`) |

Passwords are bcrypt-hashed. `POST /api/v1/auth/login` issues a seven-day JWT. The `authenticate` middleware tries a Supabase access token when Supabase is configured, falls back to the Express JWT, then resolves the application user and role from PostgreSQL. Route guards in React are a convenience; the API middleware is the enforcement point.

```mermaid
flowchart LR
    subgraph Client["React PWA"]
        UI["Role portals<br/>owner · officer · admin"]
        Public["Public verification<br/>/verify/:token"]
        IDB[("IndexedDB<br/>assignments · rules · drafts · queue")]
        SW["Service worker<br/>app-shell cache"]
    end
    API["Express API<br/>/api/v1"]
    Auth["JWT / Supabase<br/>token validation"]
    Engine["Verification engine<br/>MPE + rule version"]
    DB[("PostgreSQL<br/>Prisma")]
    UI <--> IDB
    SW --> UI
    UI --> API
    Public --> API
    API --> Auth
    API --> Engine
    Engine --> DB
    API --> DB
```

### How a verification moves through the system

1. An owner registers an instrument and the app creates a `SUBMITTED` verification application.
2. An officer opens the application; the API selects the matching rule and suggests load points from the rule's fractions and the instrument's maximum capacity.
3. Readings are posted to `/verifications/inspect` when online, or written to the IndexedDB queue and sent to `/verifications/sync` later.
4. The server re-runs the evaluation, stores the inspection and per-point readings, and updates the application and instrument status.
5. A pass creates the certificate and QR token; a fail marks the application and instrument as rejected.
6. The public QR endpoint returns a sanitised certificate, flips expired records to `EXPIRED`, and exposes revocation details when applicable.

### API route groups

Canonical prefix: `/api/v1`. The server also mounts the same routes at `/api` and `/v1` for compatibility.

| Route group | Responsibility |
| --- | --- |
| `/auth` | Login, current profile, admin user directory |
| `/instruments` | Owner instrument registry and creation |
| `/verifications` | Rules, applications, inspection submission, offline sync |
| `/certificates` | Certificate list and detail, revocation, public QR verification |
| `/analytics` | Owner, officer, and admin dashboards |
| `/audit-logs` | Admin audit trail |
| `/federation` | Adapter health and certificate export |
| `/notifications` | User notifications and read state |

## Project Structure

```text
SIH-2026/
├── backend/
│   ├── index.ts                  API bootstrap, middleware, route mounting
│   ├── prisma/
│   │   ├── schema.prisma         PostgreSQL schema and indexes
│   │   └── seed.ts               Rules, users, instruments, demo data
│   └── src/
│       ├── routes/               Auth, instruments, verifications, certificates, ...
│       ├── services/
│       │   └── verificationEngine.ts
│       ├── middleware/           JWT/RBAC and rate limiting
│       ├── adapters/
│       │   └── stateFederationAdapter.ts
│       └── docs/openapi.json
├── frontend/
│   ├── src/
│   │   ├── App.jsx               Portals, bench, certificate, public verification
│   │   ├── api.js                Bearer-token API client
│   │   └── offline/
│   │       ├── db.js             IndexedDB stores
│   │       └── syncEngine.js     Connectivity and queue sync
│   ├── public/
│   │   ├── manifest.json
│   │   └── sw.js
│   └── vite.config.js
├── render.yaml                   Backend service + static frontend
├── vercel.json                   Frontend/backend service routing
└── package.json                  Root install/build/start scripts
```

## Getting Started

### Prerequisites

- Node.js 22 LTS. Render pins `22.14.0`; Vite 8 requires Node `^20.19.0 || >=22.12.0`.
- PostgreSQL, either local or a Supabase Postgres project.
- npm.

### 1. Backend

```bash
git clone https://github.com/BitCrush777/SIH-2026.git
cd SIH-2026/backend
npm ci
cp .env.example .env
```

On PowerShell, use `Copy-Item .env.example .env`.

Set at least these values in `backend/.env`:

```dotenv
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE?schema=public"
JWT_SECRET="a-long-random-value"
```

`SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, and `SUPABASE_JWT_SECRET` are optional; the Express JWT path works without Supabase. `ALLOWED_ORIGINS` and `PUBLIC_VERIFY_BASE_URL` are optional for local development.

> The checked-in `backend/.env.example` still shows a SQLite URL, but `prisma/schema.prisma` is configured for PostgreSQL. Replace it with a PostgreSQL connection string before running Prisma.

Create the schema and seed the demo data:

```bash
npx prisma db push
npx ts-node prisma/seed.ts
npm run dev
```

`seed.ts` clears the existing tables before inserting demo users, rules, instruments, and applications, so only run it against a development database.

The API listens on `http://localhost:5000`:

- Health: `GET /api/v1/health`
- Interactive API reference: `GET /api/docs`
- Raw OpenAPI JSON: `GET /api/v1/docs`

### 2. Frontend

```bash
cd ../frontend
npm ci
cp .env.example .env
npm run dev
```

The example environment file points the client at `http://localhost:5000/api/v1`. If `VITE_API_URL` is omitted, development falls back to that same URL. `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` are only needed if you are testing the optional Supabase login path.

Vite serves the app at `http://localhost:5173`. The dev server also proxies `/api` to port 5000.

### Demo accounts

`backend/prisma/seed.ts` creates these local evaluation accounts:

| Role | Email | Password |
| --- | --- | --- |
| Owner | `techcorp@example.com` | `owner123` |
| Shop / retail owner | `shop@example.com` | `shop123` |
| Field officer | `v.sharma@emaanak.gov.in` | `officer123` |
| Administrator | `admin@emaanak.gov.in` | `admin123` |

These are demo credentials only. Do not reuse them in a deployed environment.

### Production build

```bash
npm run build --prefix backend
npm run build --prefix frontend
```

The backend build runs `prisma generate` and `tsc`; the frontend build writes a static bundle to `frontend/dist`. The root `npm run build` performs both workspace installs and builds. The root `npm run dev` starts only the backend, so run the Vite dev server separately during development.

## Testing

The repository includes standalone integration scripts rather than a CI test suite. Run them from `backend/` with the API running on port 5000 and a seeded PostgreSQL database:

```bash
npx ts-node test-suite.ts
npx ts-node test-security-auth-rbac.ts
npx ts-node test-phase5-sync-federation.ts
npx ts-node test-phase6-production-readiness.ts
npx ts-node test-supabase-auth-rbac.ts
npx ts-node e2e-workflow.test.ts
```

The scripts cover verification maths and rule evaluation, auth/RBAC, offline sync and federation, security headers and readiness checks, and an end-to-end owner-to-certificate workflow. `npm test` in `backend/package.json` is still a placeholder and does not run these scripts.

## Media

No screenshots or demo recordings are checked into this repository. The fastest way to review the UI is to run the app locally and sign in with the seeded owner, officer, and admin accounts.

## Status & Limitations

- The backend TypeScript build and the frontend Vite build both complete successfully.
- There is no working hosted demo at the moment. At the time of writing, the Vercel URL listed on the repository returns `DEPLOYMENT_NOT_FOUND`.
- The scanner is a UI simulation with sample codes and manual entry; it does not access a camera or external barcode hardware.
- The federation screen is a prototype. It writes a standardised export contract and a local `FederationLog`; node statuses are static and nothing is transmitted to a government system.
- The repository contains demo security configuration. Rotate secrets, tighten CORS, replace the in-memory rate limiter for multi-instance deployment, and review the committed defaults before exposing it publicly.

## Author & License

Built by **Sai Darshan K** ([@BitCrush777](https://github.com/BitCrush777)).

No license file is included in this repository. Add a license before redistributing or reusing the code.
