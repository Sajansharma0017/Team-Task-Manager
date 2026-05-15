## Deploying Team-Task-Manager to Railway

This guide prepares the repository so that connecting the GitHub repo to Railway requires only entering environment variables. No code changes are required.

### Overview
- Create three Railway services:
  1. Backend (Node) — use the `backend/` directory
  2. Frontend (static) — use the `frontend/` directory
  3. PostgreSQL database — Railway plugin

### Backend service settings
- Project path: `backend/`
- Build: Railway Nixpacks will run `npm install` and detect the project.
- Build command (if asked): `npm install && npm run build` (build optional)
- Start command: `node server.js` (already set in `backend/railway.json`)
- Railway port: Railway sets `PORT`; the backend reads `process.env.PORT`.

### Frontend service settings
- Project path: `frontend/`
- Build command: `npm install && npm run build`
- Start command: `node serve.js` (already set in `frontend/railway.json`)
- Important: set `VITE_API_URL` in the service environment BEFORE build. This value should be the Backend service URL (e.g. `https://<backend>.up.railway.app`).

### Database
- Add Railway PostgreSQL plugin and copy the provided `DATABASE_URL` into the Backend environment variables.
- Set `DB_DIALECT=postgres` in Backend environment variables.

### Required environment variables (Backend)
- `DATABASE_URL` — Railway Postgres connection string
- `DB_DIALECT=postgres`
- `JWT_SECRET` — strong secret (replace default `secret123` or example value)
- `FRONTEND_URL` — backend CORS origin (set to your Railway Frontend URL or `*` if desired)
- `NODE_ENV=production` (recommended)
- Optional: `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `REDIS_URL`

### Required environment variables (Frontend)
- `VITE_API_URL` — URL of backend API (must be set at build time)

### Verification steps after deployment
1. Backend: GET `https://<backend>/health` → expected JSON: `{"status":"healthy","database":"connected"}`
2. Frontend: open `https://<frontend>/` — app should load and API calls should succeed.

### Notes & Gotchas
- The repo already contains `backend/railway.json` and `frontend/railway.json` which instruct Railway to use Nixpacks and the correct start commands.
- Ensure `VITE_API_URL` is set in the Railway UI under the Frontend service environment BEFORE the build step runs.
- `JWT_SECRET` must be non-default in production; `backend/config/index.js` will throw in production if missing or unchanged.
- The Backend defaults to SQLite for development; for production set `DB_DIALECT=postgres` and `DATABASE_URL` for persistence.

### Quick checklist to give Railway when connecting GitHub
1. Select repository: Team-Task-Manager-main
2. Add service: Backend — use `backend/` folder (Start: `node server.js`)
3. Add service: Frontend — use `frontend/` folder (Build: `npm run build`, Start: `node serve.js`)
4. Add plugin: PostgreSQL — copy `DATABASE_URL` to Backend env; set `DB_DIALECT=postgres`
5. Set Backend env: `JWT_SECRET`, `FRONTEND_URL` (backend CORS), `NODE_ENV=production`
6. Set Frontend env (build-time): `VITE_API_URL` = Backend URL

If you want, I can now:
- Generate example environment variable values (safe `JWT_SECRET`, sample `.env.production` for local testing), or
- Create a simple CI / GitHub Action to run `npm run build` for the frontend and copy `dist` to a deployable artifact (optional).
