# Scan2Attend — Vercel deployment

This repository is prepared for a single Vercel project: the Vue/Vite frontend is built to `frontend/dist`, and `/api/*` is handled by the Express catch-all serverless function in `api/[...path].js`.

## Before importing into Vercel

1. Push this folder to a new GitHub repository. Do not add `.env` files or secrets.
2. Import the repository in Vercel. Keep the project root as `.` (repository root); the included `vercel.json` configures the build and output.
3. Add the environment variables listed in `.env.example` under Project Settings → Environment Variables. `FRONTEND_URL` must be the exact production origin, e.g. `https://your-project.vercel.app`.
4. Deploy.

## Database requirement

Vercel does not host a persistent MySQL server. Set `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, and `DB_NAME` to a reachable managed/cloud MySQL database. A MySQL instance running only on your laptop/XAMPP is not reachable by Vercel. Import your existing Scan2Attend database schema and data into that cloud database before using the app. The source ZIP did not include a database dump, so this project cannot create the original tables from scratch.

Set a long, unique `JWT_SECRET`. If you use the initial-admin bootstrap settings, configure them as Vercel environment variables and keep them private.

## Notes

- API calls in the frontend now use same-origin `/api` URLs; no `VITE_API_URL` is required.
- The Express app exports an application handler and does not call `listen()` in serverless mode.
- Database connection/schema checks run once per warm serverless instance. The existing schema adjustment routines still require the referenced base tables to exist and the DB user to have the required ALTER/CREATE permissions.
- Test login, attendance scanning, reports, and file/image uploads after deployment. Vercel functions are stateless and have execution/body-size limits; large uploads may need object storage.
- Do not commit `.env`, credentials, database dumps, or `.git` history from the supplied archive.
