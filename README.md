# Assignment 11 — Full-Stack Authentication & CRUD Application

Full-stack web application built with React (Vite), Node.js/Express, and MongoDB, extending the Assignment 10 reading list base with authentication and protected book CRUD operations (`admin@example.com` / `AdminPass123!`)[cite: 11].

## Project Structure & Excluded Files

- `client/` — React + Vite frontend (`http://localhost:5173`)
- `server/` — Express backend (`http://localhost:3000`, API base `/api`)
- `node_modules/` and `.env` files are intentionally excluded from Git and must not be committed[cite: 9].

## Setup & Run Steps

### 1. Environment Variables
Create `.env` files locally (do not commit them):
- `server/.env`: database connection string (e.g., MongoDB / Docker Compose URI), server port (`3000`), and JWT secret.
- `client/.env`: `VITE_API_URL=http://localhost:3000/api`.

### 2. Database Setup & Seeding
- Start MongoDB (or your Docker Compose database service) and verify it is listening.
- Run your seed script/command to populate initial records and create the administrator account (`admin@example.com` / `AdminPass123!`).

### 3. Run Backend & Frontend
- Start the Express server on port `3000` (e.g., `node --watch server.js` or `npm run dev` inside `server/`).
- Start the Vite client on port `5173` (e.g., `npm run dev` inside `client/`).

## Middleware Order & One-Line Reasons

List your Express middleware in exact registration order and give a one-line reason for each:
1. **CORS middleware** — Allows the Vite frontend origin (`http://localhost:5173`) to make cross-origin requests and preflight checks to `http://localhost:3000`.
2. **JSON body parser (`express.json()`)** — Parses incoming JSON request bodies so route handlers can read `req.body`.
3. **Authentication / JWT middleware** — Verifies bearer tokens on protected routes and attaches the authenticated user (`id`, `role`, etc.) to the request.
4. **Authorization / role check (if applicable)** — Restricts privileged actions based on user role/ownership before reaching controllers.
5. **Route handlers (`/api/auth`, `/api/books`, etc.)** — Dispatches requests to authentication and CRUD controllers.
6. **404 & centralized error-handling middleware** — Returns consistent JSON error responses (instead of HTML) when a route fails or throws.

## Verification Evidence (`curl`, `mongosh`, & Preflight)

Include your actual commands and observed outputs here:
- **Preflight / CORS check (`OPTIONS` / headers):** `curl -i -X OPTIONS ...` showing `Access-Control-Allow-Origin: http://localhost:5173`.
- **Auth & CRUD `curl` checks:** Login (`200 OK` with token), authenticated `GET` / `POST` / `PATCH` / `DELETE` on books, and unauthorized (`401`/`403`) checks.
- **Database check (`mongosh`):** Connecting with `mongosh` to confirm seeded users/books and verify persistence after create, edit, and delete actions.

## Reasoning Questions (Section 7)

- Answer each Section 7 prompt from your assignment instructions clearly and concisely based on how your auth flow, API client, and database queries work.

## Self-Study Notes (Section 8)

- Summarize key takeaways from your self-study items (such as JWT/session handling, environment configuration across Vite and Express, or MongoDB persistence).

## Challenges Faced

- Document real issues encountered during development and how you resolved them (for example, fixing the `404` API route mismatch by aligning `VITE_API_URL` in `client/.env` to `http://localhost:3000/api` and mounting auth at `/api/auth`, or reverting accidental `server/package.json` / `server/package-lock.json` edits with `git checkout`).
