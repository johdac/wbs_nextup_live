# nextupLive

A full‑stack TypeScript app for managing and browsing live music events, which built with a React + Vite frontend and an Express + MongoDB backend.

## Repo structure

- `web/` — React 19 + TypeScript + Vite UI
- `api/` — Express (TypeScript, ES Modules) API server (MongoDB via Mongoose)
- `auth/` — separate Express/TS service for authentication (if used in your deployment)
- `bruno/` — Bruno API collection (API testing)

## Tech stack

**Frontend (`web`)**
- React, React Router
- TanStack Query
- TailwindCSS (+ MUI / Emotion used in parts of the UI)
- Vite

**Backend (`api`)**
- Node.js + Express (TypeScript, ESM)
- MongoDB + Mongoose
- Zod validation
- JWT
- AWS S3 SDK + presigned uploads
- CORS configured for a single frontend origin

## API routes (backend)

From `api/src/app.ts`, the API exposes:

- `GET /` — health check (“Hello World”)
- `/events`
- `/artists`
- `/locations`
- `/upload`
- `/eventrelations`

> Note: Any unknown route returns a 404 via the error handler.

## Getting started (local development)

### 1) Prerequisites
- Node.js (recommended: latest LTS)
- npm
- MongoDB connection string (local Mongo or hosted)

### 2) Install dependencies

Frontend:
```bash
cd web
npm install
```

Backend:
```bash
cd api
npm install
```

(If you use the auth service too:)
```bash
cd auth
npm install
```

### 3) Configure environment variables

This repo uses local env files for development.

Backend (`api`) expects a file:
- `api/.env.development.local`

At minimum you’ll need:
- `PORT` — API port (e.g. `3000`)
- `WEB_URL` — frontend origin used by CORS (e.g. `http://localhost:5173`)
- (MongoDB) your connection string (often named something like `MONGODB_URI` / `DATABASE_URL` depending on your DB setup)

Auth service (if used) expects:
- `auth/.env.development.local`

Frontend (`web`) may need a Vite env file such as:
- `web/.env` or `web/.env.local`

(Exact variable names depend on your configuration in the codebase.)

### 4) Run the apps

Backend API (dev):
```bash
cd api
npm run dev
```

Frontend (dev):
```bash
cd web
npm run dev
```

Auth service (dev, if used):
```bash
cd auth
npm run dev
```

Then open the frontend URL shown by Vite (typically `http://localhost:5173`).

## Available scripts

### `api/`
- `npm run dev` — start API in watch mode using `.env.development.local`
- `npm run build` — TypeScript build
- `npm start` — run compiled server

### `web/`
- `npm run dev` — Vite dev server
- `npm run build` — typecheck/build + Vite build
- `npm run preview` — preview production build
- `npm run lint` — run ESLint

### `auth/` (if used)
- `npm run dev` — start auth server in watch mode using `.env.development.local`
- `npm run build` — TypeScript build
- `npm start` — run compiled server

## API testing

There is a `bruno/` directory for Bruno collections. Install Bruno and open the collection to run requests against your local API.

## Deployment notes

- Configure `WEB_URL` in the API to match your deployed frontend origin.
- Provide production environment variables for database, JWT secrets, and any AWS S3 credentials/settings used for uploads.

## License

Add your license here (e.g. MIT) or remove this section if not applicable.
