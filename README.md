# Routine

A local-first web app that keeps work, habits, focus time, training, health, study, money, goals and a journal in one place. The API is plain Node.js with its built-in SQLite module, and all data stays in one database file on your own machine.

[![CI](https://github.com/iamrezabarzegar/Routine/actions/workflows/ci.yml/badge.svg)](https://github.com/iamrezabarzegar/Routine/actions/workflows/ci.yml)

![The Today page of Routine in the dark theme: a sidebar with 13 pages, four summary cards for focus time, habits, training and sleep, the list of today's habits, a focus timer and a seven-day activity chart](docs/images/today-dashboard.png)

*The Today page with a fictional demo account. All screenshots in this file come from the production build running locally on 9 December 2026 (window 1440 by 900 pixels), with demo data seeded by `SEED_EMAIL=demo@example.com SEED_NAME="Demo User" SEED_PASSWORD=<a password of your choice> npm run seed`.*

## What it does

I built Routine to plan the day and review what I had logged without spreading it across several apps. The Today page pulls the day together, the other pages hold the detailed records, and the Insights page looks across all of them. Everything runs on `127.0.0.1` by default.

| Page | What it tracks |
| --- | --- |
| **Today** | Habits due, tasks on deck, a live focus timer, seven-day momentum, goals and deadlines |
| **Habits** | A tap-to-log consistency grid, current and best streaks, completion rates |
| **Tasks** | Tasks with priority, due date and estimate, and projects with their own progress and logged time |
| **Focus** | A start/stop timer or past sessions, with time split by area of life |
| **Journal** | A daily entry with mood, highlight, gratitude and tags, with full-text search |
| **Gym** | Workouts with exercises and sets, weekly volume and estimated one-rep maximum records |
| **Sports** | Football, running, swimming and anything else outside the gym |
| **Health** | Sleep, mood, energy, stress, weight, body fat, water and steps |
| **Learning** | Courses with progress, a paper and book library, and a study-time log |
| **Goals** | Year, quarter and month targets with progress you can adjust from the card |
| **Finance** | Income and spending in Toman (or Rial, USD or EUR), category breakdown, monthly budgets |
| **Insights** | A year heatmap, time allocation, habit rates, training volume and a sleep and mood correlation |
| **Settings** | Profile, theme, calendar, targets, currency, and JSON export and import |

`Ctrl`/`Cmd` + `K` opens a command palette from any page. Dates can show in the Gregorian calendar, the Persian (Jalali) calendar or both.

## Screenshots

![The Habits page: summary cards and a 30-day consistency grid with one row of colored squares per habit and the current streak at the end of each row](docs/images/habits-consistency-grid.png)

*Habits: a 30-day consistency grid. Each square is a scheduled day; tapping it logs or clears the habit, and the number at the end of a row is the current streak.*

![The Insights page: four summary cards, a year heatmap with 140 active days, a stacked bar chart of focus hours split into work and research, and a donut chart of the total split](docs/images/insights-heatmap-and-time-split.png)

*Insights over 90 days: the year heatmap (scored as described under How it works) and the tracked focus time in half-month bars.*

![The Gym page: summary cards for sessions, total volume, average session length and lifts tracked, a weekly training volume bar chart and volume by muscle group](docs/images/gym-training-volume.png)

*Gym: weekly training volume (sets times reps times weight, working sets only) and volume by muscle group.*

![The Health page: average sleep, mood, weight and steps cards, a line chart of hours slept and sleep quality, and a daily log table](docs/images/health-trends.png)

*Health: 90-day trends for sleep and a daily log of sleep, mood, energy, weight, water and steps.*

![The Finance page: income, spending, net and savings rate cards, a monthly income against spending bar chart and a donut chart of spending by category](docs/images/finance-income-and-spending.png)

*Finance: income against spending per month and the spending split by category, in Toman.*

## How it works

**Backend.** The server uses only Node.js built-ins: `node:http`, `node:sqlite` and `node:crypto`. It has no backend dependencies. It registers 68 API routes in five modules (`auth`, `core`, `body`, `life`, `insights`) over 19 SQLite tables. It also serves the built interface from `dist/`. A lookup of a record by ID goes through `owned()` in `server/routes/core.mjs`, which also matches the signed-in user.

**Frontend.** Vite, React 19, TypeScript and Tailwind CSS v4. The Today page is in the main bundle and the other 12 pages load on demand. The charts are hand-written SVG components, not a charting library. Persian dates come from the browser's own `ca-persian` calendar through `Intl.DateTimeFormat`.

**Year heatmap.** Each day gets a score from four strands, each capped at one point (`server/routes/insights.mjs`):

$$s = \min(1, r_h) + \min\left(1, \frac{t_f}{240\ \text{min}}\right) + b_w + \min\left(1, \frac{t_s}{60\ \text{min}}\right)$$

where $r_h$ is the number of habits logged as done that day divided by the number of active habits (at least one), $t_f$ the focus time, $b_w$ is 1 on a day with a workout and 0 otherwise, and $t_s$ the study time. The level shown is 0 when $s = 0$ and $\min(4, \lceil s \rceil)$ otherwise.

**One-rep maximum.** The Gym page estimates it with the Epley formula, $\widehat{\mathrm{1RM}} = w(1 + n/30)$ for a set of $n$ repetitions at weight $w$ (`server/routes/body.mjs`).

**Security.**

- Passwords are hashed with scrypt ($N = 16384$, $r = 8$, $p = 1$) and a random per-user salt, and compared in constant time.
- Sessions are random tokens; the database stores only their SHA-256 digest. The session cookie is `httpOnly` and `SameSite=Lax`.
- Every write by a signed-in user must send a session-bound CSRF token in `X-CSRF-Token`; the token is an HMAC keyed by `data/.secret` or `ROUTINE_SECRET`.
- Request bodies are validated field by field before they reach SQL.
- In-memory rate limits: 10 sign-in attempts per 15 minutes and 5 sign-ups per hour per address, plus 1,200 API requests per minute.
- Every response sends `nosniff`, `X-Frame-Options: DENY`, a same-origin referrer policy and a permissions policy; with `NODE_ENV=production` the server adds a self-only Content Security Policy. Static files are served only from `dist/`.
- A sign-in with an unknown email still runs one scrypt verification, against a placeholder hash computed once at startup, so a missing account and a wrong password take similar time (medians of 48.4 ms and 47.2 ms over 16 attempts each against a local server, Linux, 9 December 2026).

**Data.** Everything lives in `data/routine.db` (with its `-wal` and `-shm` files) and `data/.secret`. Both are ignored by git, and the CI workflow fails if either is ever tracked. Copy the database file to back it up, or use **Settings > Export backup** for portable JSON. Restoring replaces everything in the account.

## Results

I ran these checks on 9 December 2026 on Linux x86-64 with Node.js 22.23.4 and npm 10.9.9, each against a fresh database:

| Check | Result |
| --- | --- |
| `npm ci` | 92 packages installed |
| `npm run typecheck` | no errors |
| `npm run build` | passed; main bundle 319.43 kB (98.57 kB gzipped), page chunks 9.6 kB (Sports) to 21.3 kB (Learning) |
| `npm run seed` without `SEED_PASSWORD` | stopped with exit code 1 and asked for a password |
| `SEED_PASSWORD=change-me-please npm run seed` | created `you@example.com` with 140 days of fictional history |
| `npm test` against a production server, test-file defaults | 13 of 13 tests passed |
| `npm test` with the CI account (`ci@example.com`, `ci-test-password`) | 13 of 13 tests passed |
| 16 sign-in attempts each with an unknown email and a wrong password | medians 48.4 ms and 47.2 ms |
| `npm run dev` | API answered on port 5181 and Vite on port 5180, with `/api` proxied |

The seed is deterministic but anchored to the current date, so its counts change slightly from day to day. On 9 December 2026 it created 5 projects, 79 tasks, 9 habits with 716 habit logs, 431 focus sessions, 51 workouts with 816 sets, 31 sport sessions, 140 health entries, 57 study sessions, 10 readings, 264 transactions, 8 goals and 44 journal entries.

## Running it

You need Node.js 22.13 or newer, the first release where `node:sqlite` works without a flag.

```bash
git clone https://github.com/iamrezabarzegar/Routine.git
cd Routine
npm ci
npm run build
NODE_ENV=production npm start      # interface and API on http://127.0.0.1:5181
```

In PowerShell, start it with `$env:NODE_ENV='production'; npm start`. Plain `npm start` serves the same interface, but without the Content Security Policy and with every API request logged.

On a fresh database the app opens on **Set up your account**. The first account becomes the owner, and sign-up closes after it unless `ROUTINE_ALLOW_SIGNUP=1` is set.

To look around with about 140 days of invented demo data, seed before you start the server. `SEED_PASSWORD` is required, needs at least 8 characters and has no default: a password committed to a repository is a password everyone with the repository knows.

```bash
SEED_PASSWORD=pick-a-password npm run seed
```

```powershell
$env:SEED_PASSWORD='pick-a-password'; npm run seed
```

`SEED_EMAIL` (default `you@example.com`) and `SEED_NAME` (default `You`) are optional. `npm run reset`, run with the same variables, wipes the demo account's records and seeds it again, and **Settings > Erase all my data** clears everything except the account.

For development, `npm run dev` starts the API on port 5181 and Vite on port 5180 with hot reload; open `http://127.0.0.1:5180`.

### Windows desktop shortcuts

The `scripts/` folder has a launcher for Windows. Run this once after cloning:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\install-shortcuts.ps1
```

It creates three desktop shortcuts: **Routine** (start the server if needed and open the app), **Stop Routine** and **Routine (Dev)** (hot reload with visible logs). Add `-StartMenu` to add them to the Start menu, or `-Remove` to delete them. On first run the launcher installs dependencies, builds the interface and prepares the database. I did not run the shortcuts for the checks above, which ran on Linux.

## Configuration

The server needs none of these variables; `npm run seed` needs `SEED_PASSWORD`. `.env.example` lists them with their defaults. The server reads the process environment and does not load a `.env` file by itself, so either export the variables or start it with `node --env-file=.env --disable-warning=ExperimentalWarning server/index.mjs`.

| Variable | Default | Effect |
| --- | --- | --- |
| `PORT` | `5181` | Port of the server |
| `HOST` | `127.0.0.1` | Bind address. Widening it puts your data on the network. |
| `NODE_ENV` | unset | `production` sends the Content Security Policy and turns off request logging; the built `dist/` is served in either mode |
| `ROUTINE_DATA_DIR` | `./data` | Folder for the database and the secret |
| `ROUTINE_DB` | `<data>/routine.db` | Database file |
| `ROUTINE_SECRET` | generated into `data/.secret` | HMAC key for the CSRF tokens |
| `ROUTINE_ALLOW_SIGNUP` | unset | `1` keeps sign-up open after the first account |
| `SEED_EMAIL`, `SEED_NAME` | `you@example.com`, `You` | Demo account created by `npm run seed`; `npm test` signs in with `SEED_EMAIL` |
| `SEED_PASSWORD` | none for `npm run seed` (required); `change-me-please` for `npm test` | Password of the demo account |
| `ROUTINE_BASE` | `http://127.0.0.1:5181` | Server that `npm test` calls |

## Tests

`server/tests/api.test.mjs` holds 13 end-to-end tests that call a running server over HTTP: rejection of signed-out requests, sign-in, CSRF enforcement, the dashboard payload, 14 read endpoints, the task lifecycle, habit logging and streaks, the focus timer, a workout with nested sets, the per-day health update, input validation, requests for missing records, and sign-out.

The test file signs in with `SEED_EMAIL` and `SEED_PASSWORD` and falls back to `you@example.com` and `change-me-please`. Seeding with that password therefore lets `npm test` run without other settings:

```bash
SEED_PASSWORD=change-me-please npm run seed
NODE_ENV=production npm start &
npm test
```

With a different seed password or email, set the same `SEED_PASSWORD` (and `SEED_EMAIL`) for `npm test`. The CI workflow (`.github/workflows/ci.yml`) runs on every push to `main` and on pull requests: `npm ci`, type check, build, seed with a throwaway account, the API tests against a production server, and a check that no database or secret is tracked.

## Project layout

```text
server/
  index.mjs          HTTP server, router, static files
  db.mjs             schema and query helpers (node:sqlite)
  auth.mjs           scrypt hashing, sessions, CSRF
  http.mjs           body parsing, errors, cookies, rate limiting, security headers
  validate.mjs       declarative request validation
  lib/dates.mjs      date arithmetic in UTC
  routes/            auth, core, body, life, insights
  seed.mjs           140 days of fictional demo data
  tests/             API test suite
src/
  pages/             one file per page
  components/        UI kit, SVG charts, shell and command palette
  lib/               API client, dates (with Jalali), domain colors, formatting
scripts/             dev runner and the Windows launcher, stop script and shortcut installer
docs/                project report and README images
```

## Limitations

- The tests check the API, not the interface. Browser behavior and accessibility have no automated tests.
- The suite signs in to one account. Its missing-record test asks for project and goal IDs that do not exist, so it does not prove that one account can never read another account's records.
- Backup export is tested as a read endpoint, but a full export and restore round trip is not.
- Rate limits live in memory and reset when the server restarts, which suits a single-user local app only.
- The Windows shortcuts were reviewed in source but not run in my checks.

## Project report

The project report covers the scope, the design and the verification with synthetic data:
[PDF](docs/Routine%20-%20Project%20Report.pdf) | [Word](docs/Routine%20-%20Project%20Report.docx)

## License

MIT. See [LICENSE](LICENSE).

The two bundled typefaces are not covered by that license. Both are used unmodified under the SIL Open Font License 1.1, whose full text ships beside them: Instrument Sans (`public/fonts/InstrumentSans-OFL.txt`) and Geist Mono (`public/fonts/GeistMono-OFL.txt`).

## Author

Reza Barzegar, B.Sc. student in Mechanical Engineering, Sharif University of Technology
