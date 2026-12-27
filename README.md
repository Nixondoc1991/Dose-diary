# Dose-diary
Dose Diary is a medication reminder and record app. It runs as a web app and as a phone app. It helps you remember your doses and keep a record of what you took. It does not give medical advice and it does not change your doses.
# Dose Diary

A medication reminder and record-keeping tool: scan or type a medicine, set a schedule, get reminders, mark doses Taken / Snooze / Skip, and see your diary, adherence and supply.

> **Dose Diary only reminds you and keeps a record. It does not give medical advice or change your doses. Always follow what your doctor or pharmacist tells you. If you are not sure about a medicine, ask them.**

There are no paid plans, ads or in-app purchases. Every feature is available to every user.

## Quick start (Docker, one command)

This is the fastest way to run the web app. You need Docker Desktop.

```bash
git clone <your-repo-url> dose-diary
cd dose-diary
docker compose up -d --build
```

Open **http://localhost:8088**.

- The web app, API, worker, Postgres and Redis all start.
- The database is created and the built-in medicine list is loaded on first start.
- The app opens the sign-in page. Create your own account, or sign in with an account you made before.

Useful commands:

```bash
docker compose logs -f api     # API logs
docker compose down            # stop everything (data stays)
docker compose down -v         # stop everything and erase the data
```

Photos are kept in a Docker volume (`dose_uploads`). Set a long `JWT_SECRET` in your shell before you run this on a public server.

## Ready-made files

- `dose-diary-github.zip`: the source repo to upload to GitHub. No builds, no local data and no secrets are inside.
- `dose-diary-webapp.zip`: the ready-to-use web app. It needs Docker Desktop only. Unzip it, then double-click `Start Dose Diary.bat` (Windows) or run `sh start.sh` (macOS / Linux). It loads the included Docker images and opens http://localhost:8088. No internet is needed after Docker Desktop is installed.

## Run locally for development (API + web)

You need Node.js 20 or newer (tested on Node 24), npm 10+ and Docker Desktop.

```bash
# 1. Install workspace dependencies
npm install

# 2. Start Postgres and Redis only
docker compose up -d postgres redis

# 3. Configure the API
cp apps/api/.env.example apps/api/.env
#    Edit JWT_SECRET to any long random string for anything other than local dev.

# 4. Create the schema and load the built-in medicine list
npm run db:reset

# 5. Start the API (http://localhost:4000), the worker and the web app (http://localhost:5173)
#    Use three terminals:
PORT=4000 npm run dev:api
npm run dev:worker
npm run dev:web
```

Open **http://localhost:5173**. Create an account or sign in.

Notes:

- If your shell already sets a `PORT` variable (some IDE terminals do), pass `PORT=4000` explicitly as shown.
- `apps/api/.env` is created by you and is gitignored. The API reads it with `dotenv`.
- Leaving `REDIS_URL` empty turns the reminder queue into a no-op. Reminders are still stored in the `reminders` table and returned to the mobile app.
- `npm run db:seed` re-runs only the seed. `npm run db:reset` drops the schema, recreates it, and seeds.
- Host ports **55432** (Postgres) and **56379** (Redis) are used so they do not clash with other local databases. Change them in `docker-compose.yml`, `apps/api/.env` and `apps/api/.env.example` if you need other ports.
- The web app calls the API at `http://localhost:4000/v1` by default. To change it, set `VITE_API_URL` before `npm run dev:web` (see `apps/web/.env.example`).

## What is in this repo

```text
docs/                       Step documents
  01-calorie-patterns.md    Step 1: study of 10 calorie apps and the patterns we reuse
  02-prd.md                 Step 2: product requirements, personas, flows, screens
  03-architecture.md        Step 3: architecture, data flow, API contract, security, privacy
  04-safety-compliance.md   Step 4: disclaimers, AI rules, TGA / FDA device boundary, privacy
packages/schedule-engine/   Pure TypeScript core: dose generation, DST, taper, reconcile, missed rule, adherence, streaks, supply + 54 tests
apps/api/                   Fastify REST API + BullMQ worker, Postgres schema, seed, unit + integration tests
apps/web/                   React + Vite web app (smartphone layout)
apps/mobile/                Expo (React Native) app: Today diary, photo capture, reminders with actions
docker/                     Dockerfiles for the API and web app, nginx config
docker-compose.yml          Postgres 16 (host 55432), Redis 7 (host 56379), and the full web app stack (port 8088)
DECISIONS.md                Running log of product and engineering choices
TODO.md                     Status of every deliverable
LICENSE                     MIT licence
CONTRIBUTING.md             How to set up, test and send changes
.github/workflows/ci.yml    GitHub Actions: typecheck, build, unit and integration tests, mobile typecheck
```

## Mobile app (Expo)

`apps/mobile` is a standalone Expo SDK 52 project with its own `package.json`. See `apps/mobile/README.md`.

```bash
cd apps/mobile
npm install
# On a phone (Expo Go) the phone must reach your computer on the LAN.
# Create apps/mobile/.env with your computer's LAN address:
#   EXPO_PUBLIC_API_URL=http://192.168.x.x:4000/v1
npx expo start
```

The default `EXPO_PUBLIC_API_URL` is `http://localhost:4000/v1` (works in an Android emulator with `adb reverse tcp:4000 tcp:4000` and on an iOS simulator).

What the mobile app does:

- Today diary with Taken / Snooze 15 min / Skip / Undo, PRN "Log dose", extra dose, refill alerts and next dose.
- Add a medicine by photo (camera or library) -> upload -> confirmation card where every field is editable and nothing is saved until you press Save; or by catalogue search; or by typing it in. Every medicine needs a picture: hand-typed and catalogue entries ask for a photo of the box, bottle or label.
- Past medicines: a separate record of medicines you took in the past, with a picture, dates, reason and notes. It sets no reminders and does not count as an active medicine.
- Schedule builder with live server preview: times, amount, duration / end date / ongoing, weekdays, food, as-needed, taper, grace window and supply fields.
- Local reminders for upcoming doses with Taken / Snooze / Skip notification actions, plus push token registration to the API.
- Progress, supply, carers (invite, accept, permissions, revoke), settings, JSON / CSV export, account deletion.
- Tokens are kept in `expo-secure-store`. A 401 triggers a single refresh and a retry.

Limits: no icon or splash assets are declared yet; viewing another person's diary (`patientId` scope) is done on the web only; times and dates in the schedule builder are typed as `HH:mm` / `YYYY-MM-DD`; the app was typechecked (`npx tsc --noEmit`) but not run on a device in this environment.

## Checks and tests

```bash
# Everything
npm run typecheck
npm run build
npm run test            # engine (54) + API unit (30)

# API integration tests (need Postgres + Redis from docker compose)
npm run db:reset
PORT=4000 npm run test:integration -w @dose-diary/api

# Mobile
cd apps/mobile && npx tsc --noEmit
```

The integration tests use `TEST_DATABASE_URL` (`dose_diary_test`) and `TEST_REDIS_URL` (Redis database 1), drop and recreate that schema, and cover auth, medicines, the 21-dose schedule, reconcile, dose actions with idempotency, diary, stats, supply, photo upload and confirm, carer links, exports and account deletion.

Schedule engine checks include the brief's example: **2 tablets, 3 times daily, for 7 days = 21 doses** at exact UTC timestamps, plus DST gap and fall-back, taper, weekdays, PRN, travel override, missed rule with snooze, adherence, streaks and supply projection.

## Configuration (`apps/api/.env`)

| Variable | Default | Notes |
| --- | --- | --- |
| `PORT`, `HOST` | `4000`, `127.0.0.1` | API listen address |
| `PUBLIC_API_URL` | `http://localhost:4000` | Base for returned links |
| `CORS_ORIGINS` | `http://localhost:5173,http://127.0.0.1:5173` | Comma list |
| `DATABASE_URL` | `postgres://dose:dose@localhost:55432/dose_diary` | |
| `REDIS_URL` | `redis://localhost:56379` | Empty = no-op queue |
| `TEST_DATABASE_URL`, `TEST_REDIS_URL` | `.../dose_diary_test`, `redis://localhost:56379/1` | Integration tests |
| `JWT_SECRET` | dev value | Change in production |
| `ACCESS_TOKEN_MINUTES`, `REFRESH_TOKEN_DAYS` | `15`, `30` | |
| `APP_TIMEZONE` | `Australia/Sydney` | Default for new accounts |
| `UPLOAD_DIR` | `./var/uploads` | Photo files (gitignored) |
| `MAX_UPLOAD_BYTES` | `8388608` | 8 MB |
| `RECOGNITION_PROVIDER` | `mock` | `http` for hosted recognition |
| `VISION_API_BASE_URL`, `VISION_API_KEY`, `VISION_MODEL` | empty | OpenAI-compatible chat completions with an image part |
| `GOOGLE_VISION_API_KEY` | empty | Optional OCR step before the vision model |
| `PUSH_SENDER` | `log` | `expo` to send Expo push notifications |

Web: `VITE_API_URL` (default `http://localhost:4000/v1`; the Docker web image builds with `/v1` and nginx forwards it to the API). Mobile: `EXPO_PUBLIC_API_URL`.

## API overview

Base path `/v1`. JSON in and out. `Authorization: Bearer <accessToken>`. Every patient-scoped endpoint accepts `?patientId=<uuid>` to act for a linked patient; a carer needs an active link (`view` for reads, `manage` for changes). Errors are `{ "error": { "code", "message", "details"? } }`. The full contract is in `docs/03-architecture.md` §5.

- **Auth and profile**: `POST /auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout`; `GET /me`, `PATCH /me`, `DELETE /me`.
- **Catalogue and medicines**: `GET /catalogue/search?q=`, `GET /catalogue/barcode/:code`; `GET/POST /medications`, `GET/PATCH/DELETE /medications/:id` (DELETE archives).
- **Schedules**: `POST /schedules/preview` (no save), `POST /medications/:id/schedules`, `PATCH /schedules/:id` (reconciles future pending doses), `DELETE /schedules/:id`.
- **Diary and doses**: `GET /diary?from=&to=`, `GET /doses/:id`, `POST /doses/:id/take|skip|snooze|undo`, `POST /doses/extra` (idempotency key).
- **Stats**: `GET /stats/adherence?from=&to=`.
- **Supply**: `GET /supply`; `PUT /medications/:id/supply`, `POST .../supply/refill`, `POST .../supply/adjust`, `DELETE .../supply`.
- **Photos**: `POST /photos` (multipart `photo`, optional `mockHint`), `POST /medication-photos` (picture only, for hand-typed or catalogue medicines), `GET /photos/:id`, `GET /photos/:id/image`, `POST /photos/:id/confirm`, `DELETE /photos/:id`.
- **Past medicines**: `GET /past-medications`, `POST /past-medications` (needs `photoId`), `DELETE /past-medications/:id`.
- **Reminders and push**: `GET /reminders?from=&to=`; `POST/DELETE /push-tokens`.
- **Carers**: `GET /carers`, `POST /carers/invite`, `POST /carers/accept`, `PATCH /carers/:id`, `DELETE /carers/:id`.
- **Exports and health**: `GET /export.json`, `GET /export.csv?from=&to=`, `GET /health`.

### Photo recognition in development

`POST /photos` with `RECOGNITION_PROVIDER=mock` returns a deterministic extraction chosen by the optional `mockHint` form field: `amoxicillin`, `metformin`, `atorvastatin`, `ibuprofen`, `low` (low confidence), `nomatch`, or empty for an automatic pick from the image bytes. The photo result is a proposal only: `requiresConfirmation` is always `true`, and a medicine is created only by `POST /photos/:id/confirm`.

### Built-in medicine list

The bundled list is an original starter list (20 common generics, placeholder barcodes). It is labelled in the app as a built-in list, and the user is told to check their own box or label. No PBS, TGA, RxNorm or openFDA data is bundled. See `docs/03-architecture.md` §7 for the licensing notes on importing real data later.

## No paid plans

Every feature is available to every user: any number of active medicines and past medicines, photo scans, full stats history, supply tracking and refill alerts, carer sharing, JSON export and CSV export. There is no billing, no paywall and no ads.

## Safety and compliance summary

- No dose suggestions, no diagnosis, no advice on what to take. The schedule builder only carries what the user enters.
- Two simple safety checks (starter rule list, not clinical data): an **allergy alert** refuses a medicine that matches the user's allergy list and shows a red alert; a **first-time clash warning** stops a high-risk pair until the user reads it and presses "I understand". Both tell the user to check with their pharmacist or doctor. See `docs/03-architecture.md` §5.9 and `docs/04-safety-compliance.md` §5.
- Every AI-extracted field is shown, editable, and confirmed by the user. Low confidence shows "Some details are not clear. Ask your pharmacist or doctor before you save this."
- TGA and FDA medical-device boundary and the features that would cross it are written down in `docs/04-safety-compliance.md` §4.
- Passwords use scrypt with per-user salt. Refresh tokens are random, stored hashed, rotated on refresh and revoked on logout. Carer access is permission-checked per request and audited. `DELETE /me` removes the account data, sessions, links and photo files immediately and anonymises audit rows.
- Privacy notice text, an onboarding consent step with checkboxes, and a JSON data export are in the app. Legal review, DPAs and a DPIA are listed as pre-launch items in `TODO.md`.

## Known limits of this MVP build

- Real PBS / RxNorm / openFDA import, hosted OCR keys and push delivery to a real device are not set up; the adapters and notes are in place.
- The hosted HTTP recognition provider code path has not been run with real keys.
- Reminder delivery by the worker was verified by a live smoke test of startup and job restore, not by waiting for a timed push.
- The web screens were checked in a browser preview. The mobile app was typechecked only and not run on a device or simulator in this environment.

## Web layout

The web app uses a smartphone layout: a single phone-width column, a top bar and a bottom tab bar (Today, Diary, Medicines, Progress, More). On a desktop screen it sits in a centred phone frame. Supply, Carers, My allergies and Settings are on the More page.

## License

MIT. See `LICENSE`.
