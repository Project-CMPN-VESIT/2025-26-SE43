# Field Project

Monorepo for the Field Project platform.

## What is here
- `backend` - Express API, auth, notifications, marketplace, reports, sensor endpoints
- `apps/user-app` - citizen/user web app
- `apps/admin-app` - admin dashboard
- `apps/worker-app` - worker field app

## Requirements
- Node.js 18+; Node 22+ is recommended
- npm 9+
- Supabase project and keys
- Gemini API key
- OpenAI API key if you use AI routes
- Twilio credentials if WhatsApp/report delivery is enabled

## Install
From the repo root:

```bash
npm install
```

## Environment
Create `backend/.env` from the example:

```bash
copy backend\.env.example backend\.env
```

Backend variables currently expected by the server:

```env
PORT=5000
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
JWT_SECRET=
ADMIN_API_KEY=
SENSOR_API_KEY=
GEMINI_API_KEY=
OPENAI_API_KEY=
USER_APP_URL=http://localhost:5173
ADMIN_APP_URL=http://localhost:5174
WORKER_APP_URL=http://localhost:5175
BACKEND_BASE_URL=http://localhost:5000
```

If you use Twilio, set all three together:

```env
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_WHATSAPP_FROM=
```

Frontend apps can use:

```env
VITE_API_BASE_URL=http://localhost:5000/api
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
```

## Run
From the repo root:

```bash
npm run dev
```

That command:
- clears common dev ports first
- starts backend, user, admin, and worker together
- uses these ports by default:
	- backend `5000`
	- user `5173`
	- admin `5174`
	- worker `5175`

## Other scripts
Root:
- `npm run dev:backend`
- `npm run dev:user`
- `npm run dev:admin`
- `npm run dev:worker`
- `npm run test`
- `npm run test:e2e`

Backend:
- `npm run start`
- `npm run seed:demo`
- `npm run seed:geo`
- `npm run seed:maharashtra`

## Useful files
- `backend/.env.example` - env template
- `backend/src/config/validateEnv.js` - lists required backend env vars
- `backend/src/server.js` - backend startup entry

## Troubleshooting
- `FATAL: JWT_SECRET environment variable is not set` - add `JWT_SECRET` to `backend/.env`
- `FATAL: Missing required environment variables` - add `SENSOR_API_KEY` and the other required backend keys
- `EADDRINUSE` - kill stale Node/Vite processes, then run `npm run dev` again
- CORS or login failures - check the app URLs in `backend/.env`

## Notes
- Do not commit real secrets.
- Keep the backend `.env` aligned with `backend/.env.example`.
