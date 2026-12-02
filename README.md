# Himbo-Mode

Gamified, mobile-first workout tracker. 8-bit pixel-art game world under Apple-style liquid-glass chrome. Installable PWA, DE/EN, light/dark, passkey sign-in.

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, React Router, TanStack Query, Zustand
- **Backend:** one Cloudflare Worker (static assets + Hono API), Cloudflare D1, Zod
- **Auth:** passkeys (`@simplewebauthn/*`), one-time recovery codes, `HttpOnly` session cookie
- **Tests:** Vitest (game logic), Playwright (happy path with a virtual authenticator)

Conventions and design rules for contributors are in [`CLAUDE.md`](CLAUDE.md).

---

## Local development

Requirements: Node.js 22+ and npm. No Cloudflare login is needed for local development: wrangler simulates D1 on disk.

```bash
npm install
```

```bash
npm run db:migrate:local
```

```bash
npm run dev
```

Open http://localhost:5173. `npm run dev` creates `.dev.vars` from `.dev.vars.example` on the first run (`RP_ID=localhost`).

### Testing passkeys on localhost

Browsers allow WebAuthn on `http://localhost` without HTTPS, so sign-up works out of the box:

- **macOS / iOS Safari, Chrome, Edge:** use Touch ID, your phone (QR code) or a password manager that stores passkeys.
- **Without real hardware:** Chrome DevTools → ⋮ → *More tools* → *WebAuthn* → *Enable virtual authenticator environment* → add an authenticator (protocol `ctap2`, *Supports resident keys* and *Supports user verification* checked).
- **On a phone in your LAN:** passkeys need a secure origin, so plain `http://192.168.x.x` will not work. Use a tunnel such as `cloudflared tunnel --url http://localhost:5173`, then set `RP_ID` to the tunnel host and add its URL to `ORIGINS` in `.dev.vars`.

### Commands

| Command | What it does |
|---|---|
| `npm run dev` | Dev server with the Worker running in workerd |
| `npm run check` | Type-check, lint and unit tests |
| `npm run e2e` | Playwright happy path (starts the dev server; run `npx playwright install chromium` once) |
| `npm run build` | Production build into `dist/` |
| `npm run db:migrate:local` / `:remote` | Apply D1 migrations locally / to Cloudflare |
| `npm run seed:gen` | Regenerate the exercise seed SQL from `shared/data/exercises` |
| `npm run icons` | Regenerate the app icon and all PNG sizes |

---

## Setup

Production runs at **https://himbo-mode.fskerscher.workers.dev**. Cloudflare builds and deploys the app itself from GitHub (Workers Builds). No API tokens or GitHub secrets are needed.

Already done: the D1 database `himbo-mode` exists and its id plus the passkey settings (`RP_ID`, `ORIGINS`) are in `wrangler.jsonc`.

Remaining one-time steps in the Cloudflare dashboard:

1. *Workers & Pages* → *Create* → *Import a repository* → select `floptimismus/Himbo-Mode`.
2. **Project name:** `himbo-mode` (must match `name` in `wrangler.jsonc`).
3. **Build command:** `npm run build`
4. **Deploy command:** `npx wrangler d1 migrations apply DB --remote && npx wrangler deploy`
5. **Non-production branch deploy command:** keep `npx wrangler versions upload`. Do **not** add migrations there, or every branch would change the production database.
6. *Deploy*. If the first build fails, the build log in the dashboard says why.

**Passkeys are bound to `RP_ID`.** Switching to a custom domain later invalidates every existing passkey (users would sign in once with a recovery code and add a new passkey). To use a custom domain: add it under the Worker → *Settings* → *Domains & Routes*, then set `RP_ID` to the domain and `ORIGINS` to `https://<domain>` in `wrangler.jsonc`.

---

## Deploy flow

- **Push to `main`** → Cloudflare Workers Builds runs `npm run build`, applies new D1 migrations and deploys.
- **Other branches** → Cloudflare uploads a preview version (no migrations). Previews share the production database and their URL is not in `ORIGINS`, so sign-in there is expected to fail.
- **Every push and pull request** → GitHub Actions (`.github/workflows/ci.yml`) runs type-check, lint, unit tests, build and the Playwright happy path.
- **Migrations** are append-only: add a new numbered file in `migrations/`, never edit one that has been applied.

---

## How the game works

All rules are pure, unit-tested functions in `shared/game`, with every tunable number in `shared/game/constants.ts`. The server recalculates everything when a workout is saved, edited or deleted; the client never sends XP.

- **XP per workout:** completed sets (weighted by set type and reps/hold time) + cardio/rugby minutes × intensity (RPE) + streak bonus + personal-best bonus + duration bonus + weekly-goal bonus. Capped at 600 XP per workout and 1 500 XP per day; cardio minutes cannot exceed the workout's real duration.
- **Levels:** XP for level *L* = 100 × (L−1)^1.6, up to level 99, with 16 rank titles from *Couch Potato* to *Himbo Legend*.
- **Weekly streak:** a week counts when the weekly goal (1–7, default 3) is met. Every silver or gold trophy earns a streak freeze (max. 2), used automatically for a missed week.
- **Trophies:** 36 trophies, most with bronze/silver/gold tiers.
- **Personal bests:** heaviest weight, Epley e1RM (≤ 12 reps), most reps, best volume, longest time/distance, fastest pace (≥ 1 km).
- **Quests:** extension point in `shared/game/quests.ts` (not active in v1).

## Privacy

No email is stored. Leaderboards show only username, display name, avatar, level and score, and only for users with *Show me on leaderboards* enabled (default on). Recent workouts on a profile are private by default. Users can export all their data as JSON and delete their account in Settings.
