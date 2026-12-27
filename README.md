# Krikbuzz Live

Live cricket scoring, predictions and AI commentary. TypeScript end to end:
React + Vite + Tailwind (web) and Node + Express + `ws` (server), served from a
single origin.

## Status

Feature-complete: live simulator, WebSocket ball feed with replay, JWT auth with
roles, over predictions + idempotent scoring, leaderboard, moderated chat, AI
commentary and Ask-the-match. See [ARCHITECTURE.md](./ARCHITECTURE.md) for the
design and the full API contract.

## Contract summary

| Method & path | Notes |
| --- | --- |
| `GET /api/health` | `{"status":"ok"}` |
| `POST /api/auth/signup` / `login` | `{token,user}`; signup ignores a client `role` |
| `GET /api/matches` | includes live `innings`, `currentOver`, `openPredictionOver` |
| `GET /api/matches/:id/balls?since=<seq>` | every ball after `seq` |
| `WS /ws?matchId=&since=` | `type:"ball"` with increasing `seq`, plus `scoreboard`/`commentary`/`leaderboard`/`chat`/`snapshot` |
| `POST /api/matches/:id/predictions` | `{innings,over,bucket}`, `bucket ∈ {0-5,6-10,11+}` |
| `GET /api/matches/:id/leaderboard` | points from settled predictions |
| `POST /api/matches/:id/chat` | `{text}`; `422` abuse, `429` rate limit |
| `POST /api/matches/:id/ask` | `{question}` → `{answer,source}` |
| `POST /api/matches/:id/simulate` | admin only |

## Layout

```
krikbuzz-live/
├── apps/server   # Express API + WebSocket hub + static web hosting
├── apps/web      # React 19 + Vite + Tailwind v4 client
├── scripts       # ws-smoke.mjs (WebSocket smoke test)
├── Dockerfile    # builds web + server into one image
└── render.yaml   # Render blueprint
```

## Local development

```bash
npm install
npm run dev          # server on :8080, web dev server on :5173
```

Open http://localhost:5173. Vite proxies `/api` and `/ws` to the server.

## Run just the server

```bash
npm run build:web        # or: npm run build
npm run dev:server
curl http://localhost:8080/api/health      # {"status":"ok"}
node scripts/ws-smoke.mjs                  # prints balls received over the socket
```

## Environment

Copy `.env.example` to `.env` and fill in values. Never commit `.env`.

| Variable | Purpose |
| --- | --- |
| `PORT` | Server port (default 8080) |
| `DATABASE_URL` | Postgres connection string (Supabase, Mumbai region) |
| `REDIS_URL` | Optional; enables cross-instance pub/sub (Phase 9) |
| `JWT_SECRET`, `JWT_EXPIRES_IN` | Auth token signing (Phase 2) |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Seeded admin account (Phase 2) |
| `GROQ_API_KEY`, `GROQ_MODEL` | Primary LLM |
| `GEMINI_API_KEY`, `GEMINI_MODEL` | Fallback LLM |

## Deploy (one manual step)

The always-on Node service must run on a container host (Render/Railway/Fly),
not a serverless platform, because it keeps a persistent WebSocket server and a
2.5s simulator loop alive.

1. Create a Render account and a **Blueprint** from this repo (`render.yaml`).
2. Paste the secret values (`DATABASE_URL`, `JWT_SECRET`, `GROQ_API_KEY`, …) in
   the Render dashboard when prompted.
3. Open `https://<service>.onrender.com/api/health` and confirm `{"status":"ok"}`.
