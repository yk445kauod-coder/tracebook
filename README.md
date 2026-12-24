# TraceBook

<p align="center"><img src="brand/banner.svg" alt="TraceBook - reading streaks that forgive" width="100%"></p>

A reading-habit tracker you can install: log what you read, keep the streak alive, and
have the evidence a year later. Offline-first PWA, Arabic and English, with an AI reading
coach.

| | |
|---|---|
| **App** | `web/` — Next.js 14 (App Router), TypeScript, Tailwind, shadcn/ui |
| **Storage** | Dexie (IndexedDB) locally; Supabase Postgres when signed in |
| **Backend** | `supabase/functions/agent` (coach) and `supabase/functions/push` (reminders) |
| **State** | Working PWA. 28 tests pass, `next build` prerenders every route |
| **Licence** | MIT |

## What it does today

- **Sessions.** Log a book, pages and minutes. Streaks count reading days and forgive the
  rest days and review days you planned in advance (`web/src/lib/reading.ts`).
- **Library.** Books with status, notes, quotes and a detail view.
- **Stats.** Daily activity heatmap, totals, averages and a projected finish date that
  skips your rest days.
- **Goals and weekly reviews.** Daily/weekly targets and a review of the week that passed.
- **Public shelf.** A shareable shelf of what you have finished.
- **Two languages.** Arabic and English in one layout, IBM Plex Sans and IBM Plex Sans
  Arabic, right-to-left where Arabic is chosen.
- **Installable and offline.** A service worker caches the app; the local database is the
  source of truth, so a lost connection does not lose a session.
- **AI reading coach.** A Supabase edge function answers questions about the shelf.
- **Admin view.** For the instance owner: users, plans and usage.

## Run it

```bash
cd web
npm install
npm run dev      # http://localhost:3000
npm test         # 28 tests: streak maths and i18n
npm run build    # production build
```

The app runs as a guest without any configuration. Sign-in, sync, the coach and push
reminders need a Supabase project:

```bash
# web/.env.local
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
```

`supabase/migrations/` holds the schema the sync layer expects. The edge functions need
their own secrets (a model key for `agent`, VAPID keys for `push`); without them those two
buttons fail and the rest of the app is unaffected.

## Tests and builds

```
$ npm test -- --run
 ✓ src/__tests__/reading.test.ts  (20 tests)
 ✓ src/__tests__/i18n.test.ts      (8 tests)
 Test Files  2 passed (2)   Tests  28 passed (28)

$ npm run build
 ✓ Compiled successfully ... ○ (Static) prerendered as static content
```

CI runs the same two commands on every push (`.github/workflows/ci.yml`).

## What is not built yet

- No native mobile app in this repository. The sync layer mirrors the schema an Expo
  client already used, but that client is not here.
- No offline write queue for a signed-in reader: sync pushes whole tables when it runs.
- `npm audit` reports 50 advisories in the dependency tree, mostly in Next 14 and its
  build chain. Moving to Next 15 is the fix and it is a separate piece of work.
- The AI coach depends on a model key you supply; there is no hosted instance of it.

## Layout

```
web/src/app/          routes: landing, app, coach, library, notes, stats, profile,
                      public-shelf, admin
web/src/lib/          reading maths, Supabase client, sync, wiki helpers
web/src/components/   UI, including the shadcn primitives in components/ui
supabase/             edge functions and migrations
```

---

Built by [Egytronic](https://egytronic.pages.dev/) — Youssef Khamis Ibrahim.
