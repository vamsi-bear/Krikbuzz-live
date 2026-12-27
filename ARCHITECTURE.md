# Architecture

Krikbuzz Live is a live cricket scoring app: a ball-by-ball simulator, real-time
fan experience (predictions, chat, leaderboard) and AI commentary / Q&A.
TypeScript end to end, served from a single origin.

## Stack

| Layer | Choice | Why |
| --- | --- | --- |
| Web | React 19 + Vite 7 + Tailwind v4 | Mobile-first UI, tiny bundle, one build artefact |
| API + realtime | Node + Express 5 + `ws` | One process serves `/api`, `/ws` and the built web app |
| Storage | Postgres (Supabase) in prod; in-memory locally | Same interface, swappable |
| Cache / bus | Redis pub/sub when `REDIS_URL` set; in-memory otherwise | Optional cross-instance fan-out |
| Validation | `zod` | Parse every request body at the boundary |
| Auth | `jsonwebtoken` + `bcryptjs` | Bearer JWT, salted password hashes |
| AI | Groq (primary) → Gemini (fallback) | One `llm.ts` interface; both keys optional |

## Repository layout

```
krikbuzz-live/
├── apps/
│   ├── server/            # Express API + WS hub + static web hosting
│   │   └── src/
│   │       ├── scoring/   # PURE scoreboard function (no state, no IO)
│   │       ├── simulator/ # ball generator, cycles, leader lock
│   │       ├── store/     # MemoryStore (Postgres-shaped interface)
│   │       ├── realtime/  # WS hub + event builders
│   │       ├── routes/    # auth, matches, chat, ask
│   │       ├── middleware/# JWT auth + sliding-window rate limits
│   │       ├── ai/        # commentary, moderation, query router
│   │       └── llm/       # provider-agnostic LLM client
│   └── web/               # React app (components, panels, lib)
├── scripts/               # api-smoke.mjs, ws-smoke.mjs
├── Dockerfile             # builds web + server into one image
└── render.yaml            # Render blueprint (always-on, Singapore)
```

## Runtime topology

A single Node process owns everything on one origin:

```
Browser ──HTTP──▶ /api/*  ─┐
        ──WS────▶ /ws     ─┼─▶ Express app + ws server  ─▶ MemoryStore / Postgres
        ──HTTP──▶ /*      ─┘   (serves built web/dist)
```

Serving the API, the socket and the static bundle from the same origin removes
CORS entirely and lets a single WebSocket URL be derived from `location.host`.

## Request flow (one ball)

1. The `Simulator` picks a weighted outcome and calls `store.appendBall(...)`.
   `appendBall` assigns the next **monotonic `seq`** for the match (`nextSeq`),
   which never resets across loops or restarts.
2. `onBall` recomputes the scoreboard from the stored balls and **broadcasts
   immediately**: a `ball` event, then a `scoreboard` event. The AI is never in
   this critical path.
3. If the ball started a new over/innings/cycle, the previous over's predictions
   settle (idempotently) and a `leaderboard` event is pushed.
4. *After* the broadcast, commentary is generated asynchronously and pushed as a
   `commentary` event carrying the ball's `seq`.

## Data model

| Table | Key fields | Notes |
| --- | --- | --- |
| `users` | id, email, name, password_hash, role | `role` is `fan` \| `admin`; **signup ignores any client-sent role** |
| `matches` | id, title, team_a, team_b, overs_per_innings, status, **seq**, active_cycle_id | `seq` is the monotonic per-match counter |
| `cycles` | id, match_id, label, is_active, started_at, ended_at | one per simulation loop; keeps old scores from mixing |
| `balls` | id, match_id, cycle_id, seq, innings, over_no, ball_in_over, bat_runs, extra_runs, extra, is_legal, is_wicket, wicket_type, striker, non_striker, bowler, boundary | the single source of truth |
| `predictions` | id, user_id, match_id, cycle_id, innings, over_no, bucket, points, settled_at | unique on (user, match, cycle, innings, over) |
| `chat_messages` | id, match_id, user_id, user_name, text | text is HTML-escaped before storage |
| `commentary` | id, match_id, seq, text | one line per ball, keyed by `seq` |
| `prediction_totals` | user_id, match_id, points, correct, predicted | survives pruning so the leaderboard never resets |

## HTTP API contract

| Method & path | Auth | Body / notes |
| --- | --- | --- |
| `GET /api/health` | — | `{"status":"ok"}` |
| `POST /api/auth/signup` | — | `{email,password,name}` → `{token,user}` (role forced to `fan`) |
| `POST /api/auth/login` | — | `{email,password}` → `{token,user}` (rate-limited) |
| `POST /api/matches/:id/predictions` | fan | `{innings,over,bucket}`; `bucket ∈ {0-5,6-10,11+}`; late/duplicate → `409` |
| `GET /api/matches` | — | list with live `innings`, `currentOver`, `openPredictionOver` |
| `GET /api/matches/:id/balls?since=<seq>` | — | `{balls:[...]}` every ball after `seq` |
| `GET /api/matches/:id/leaderboard` | — | `{leaderboard:[...]}` |
| `POST /api/matches/:id/chat` | fan | `{text}`; `422` abuse, `429` >5 per 10s |
| `POST /api/matches/:id/ask` | optional | `{question}` → `{answer,source}` |
| `POST /api/matches/:id/simulate` | admin | force one delivery; `403` for non-admins |
| `WS /ws?matchId=&since=` | — | pushes `ball` (with `type:"ball"` and increasing `seq`), `scoreboard`, `commentary`, `leaderboard`, `chat`, `snapshot` |

## Real-time design

**Replay race.** On connect the hub is already subscribed; it buffers live `ball`
events, replays history (`seq > since`), then flushes the buffer **dropping any
`seq` already sent**. The result is no gaps and correct order regardless of when
history and live traffic interleave. A `snapshot` is then sent so the client can
render the current score immediately.

**Heartbeat.** The hub pings every 30s and terminates clients that never pong,
and drops any client whose `bufferedAmount` exceeds 1 MB — a slow client can
never grow the server's memory without bound.

**Client reconnect.** The web client reconnects with exponential backoff and
always resumes from the last `seq` it saw, so a dropped connection heals itself.

## Scoring is a pure function

`computeScoreboard(balls, oversPerInnings)` derives the entire scoreboard from
the **stored balls only** — there is no cached score state to drift. Rules:

- A wide or no-ball adds a run but is **not a legal ball**, so the over does not
  advance.
- Byes and leg-byes add runs to the team but are not charged to the bowler.
- Strike rotates on odd bat runs; the striker otherwise faces again.
- Over count is `floor(legalBalls/6) + 1`; over numbers start at **1**.
- `openPredictionOver` is the next over that has not started yet.

Because it is a pure function of data, it is trivially unit-testable.

## Simulator and cycles

A weighted outcome table (dot, 1-6, wide, no-ball, bye, leg-bye, wicket) drives
one delivery every 2.5s. The simulator handles wickets (next batter in), strike
rotation, over changes, innings change, target chase, and loops forever. **Each
loop runs in a fresh `cycle`** (`startCycle` assigns a new id) so `seq` keeps
climbing while scores never mix between loops. On boot it resumes from the active
cycle's last ball. Only the instance holding the leader lock runs the simulator.

## Auth & roles

JWT carries `sub` and `role`; the middleware resolves the user from the token.
`requireAuth` returns **401** when no/invalid token; `requireAdmin` returns **403**
when the token is valid but the role is not `admin`. The admin account is seeded
from `ADMIN_EMAIL` / `ADMIN_PASSWORD` on boot. Login is rate-limited per IP.

## AI design

**One interface.** `llm.ts` exposes `generate()`, trying Groq then Gemini with a
per-call timeout (`AbortSignal.timeout`) and a retry limit; it returns `null` on
total failure so callers can fall back.

**Commentary guardrails.** One line per ball, generated only while fans are
connected, cached by ball features, capped at ~18 LLM calls/minute (free tiers
cannot take one call every 2.5s). Output is **rejected** if it contains a digit or
a capitalised proper noun that was not in the ball data, and a template guarantees
every ball still has a line.

**Ask the match.** The LLM only **picks a function name** from a fixed list
(`top_scorer`, `best_bowler`, `score`, `run_rate`, `required_rate`, `partnership`,
`last_over`, `boundaries`, `player_figures`, `fall_of_wickets`). The server runs
the query and formats the numbers, so a prompt-injected model can never invent a
statistic, do maths, or write SQL. A keyword router covers the same questions when
the LLM is down, and unsupported questions get a polite refusal.

## Scaling (multi-instance)

Routes and the hub are stateless. With `REDIS_URL` set, events fan out over Redis
pub/sub so two instances behind a proxy both receive every goal and every fan gets
its own socket. The simulator is guarded by a distributed lock so exactly one
instance bowls. Chat rate-limit counters move to Redis so the 5/10s limit is shared
across instances. Balls are pruned per cycle (keeping the last few) while
`prediction_totals` are retained, so free storage never fills and the leaderboard
is never lost.

## Deployment

The service must stay awake (a persistent socket + a 2.5s loop), so it runs on a
container host, not serverless. `render.yaml` defines an always-on service in the
Singapore region close to India, with `healthCheckPath: /api/health`. The DB
(Supabase) runs in the Mumbai region for low latency.

## Trade-offs / next

- Persistence is behind a `MemoryStore` interface; the Postgres implementation is
  the next swap and does not touch any route.
- Redis pub/sub and the leader lock are wired behind the same pattern for the
  two-instance phase.
- Next: an offline scorecard PWA, wicket push notifications, and voice Ask.
