# Umra Hub

**A step-by-step planner for Indonesians doing Umrah on their own, without a travel agency.**

Independent ("mandiri") Umrah is cheaper and more flexible than a package tour, but the preparation is scattered across WhatsApp groups, blog posts and spreadsheets: which documents, in what order, how much it will cost in Rupiah, and which local providers to trust in Saudi Arabia. Umra Hub turns that into one personal checklist tied to your departure date, with cost estimates, provider listings and shared group schedules.

**Live:** [umrahub.vercel.app](https://umrahub.vercel.app) · Bahasa Indonesia and English

> **Status: MVP in progress.** Onboarding, trip checklist, budget, guides, community notes, notifications and provider profiles are live. The shared-schedule backend (Jadwal) is merged; its search and join screens are being built. See [Status](#status).

<p align="center">
  <img src="docs/screenshots/umrahub-dashboard.png" width="800" alt="Home after sign-in: active trip with progress and the next tasks to do">
</p>
<p align="center"><sub>Home after sign-in: the active trip, overall progress, and what to do next.</sub></p>

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/umrahub-muthawif-profile.png" alt="Muthawif profile: verified badge with date, rating, bio, catalogue and the travel agency they work with"></td>
    <td width="50%"><img src="docs/screenshots/umrahub-travel-profile.png" alt="Travel agency profile: verified, catalogue, and the muthawif affiliated with it"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Muthawif profile</b>: verification date, rating, catalogue, and the agency they work with</sub></td>
    <td align="center"><sub><b>Travel profile</b>: the same model from the other side, listing its affiliated muthawif</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/umrahub-provider-reviews-schedules.png" alt="Provider reviews with star ratings and the provider's upcoming schedules with price per person in SAR"></td>
    <td width="50%"><img src="docs/screenshots/umrahub-trip-checklist.png" alt="Trip checklist grouped by how long before departure, with cost per person and status"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Reviews and schedules</b>: ratings from pilgrims and the provider's upcoming dates, priced per person in SAR</sub></td>
    <td align="center"><sub><b>Checklist</b>: steps grouped by time before departure, each with a cost range and status</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/umrahub-step-guide.png" alt="Step guide: what to do, what to bring, tips, official source and a button to report outdated info"></td>
    <td width="50%"><img src="docs/screenshots/umrahub-landing-desktop.png" alt="Landing page with Google sign-in"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Step guide</b>: steps, documents, tips, official source, "report outdated info"</sub></td>
    <td align="center"><sub><b>Landing</b>: Google sign-in, Indonesian and English</sub></td>
  </tr>
</table>

---

## What it does

| Feature | What the user gets |
|---|---|
| **Onboarding** | Google sign-in, then a short wizard (departure date, travellers, departure city) that creates the first trip |
| **Trip checklist** | Preparation steps generated for that trip, configurable per trip, with progress tracking |
| **Step guides** | Markdown guide for every step; users can report information that is out of date |
| **Budget** | Cost estimates in Rupiah per step, with per-city overrides, plus trip legs (flights and land transport) |
| **Community notes** | Comments on each step with up/down votes and content flags for moderation |
| **Notifications** | In-app reminders as step deadlines approach |
| **Providers** | Profiles of local service providers (transport, guides, …) with catalogue items, affiliations, verifications and reviews |
| **Jadwal (shared schedules)** | Join a provider's scheduled trip, pick a vehicle option, see how many seats are taken, upload payment proof (in progress) |

## Architecture

```mermaid
flowchart LR
    U[Browser] --> N[Next.js 15 App Router<br/>Server Components + Server Actions<br/>Vercel]
    N -->|@supabase/ssr<br/>session cookie| SA[Supabase Auth<br/>Google OAuth]
    N -->|queries as the signed-in user| DB[(Supabase Postgres<br/>Row Level Security)]
    DB -. security definer<br/>aggregates only .-> N
```

- **Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 4**, deployed on Vercel.
- **Supabase**: Postgres, Google OAuth and session cookies through `@supabase/ssr` middleware.
- **next-intl** for Indonesian and English (`messages/id.json`, `messages/en.json`).
- No separate backend service. Server Actions run as the signed-in user, and **the database enforces who can read what** through Row Level Security, not the application code.

## Engineering decisions worth a look

**Authorization lives in the database.**
21 tables, 47 RLS policies. Trip access always goes through one function, `is_trip_member`, so adding shared trips later means changing that function, not every policy. Anonymous users can't read schedules; signed-in users see only published ones.
→ `supabase/migrations/`

**Aggregates without leaking rows.**
Jadwal search has to show how many seats other people have taken, but `participations` rows are private to their trip. A `security definer` function returns seat counts per option only, never who joined.
→ `supabase/migrations/20261116120657_jadwal_option_capacity.sql`

**The schema is tested, not just the UI.**
11 pgTAP suites (`supabase test db`) check RLS from two different users' points of view, constraints, seed content and every feature's tables. On top of that, 45 Vitest files cover server actions, query builders, validation, date logic and components.
→ `supabase/tests/`, `src/**/*.test.ts(x)`

**Status transitions have one owner each.**
In Jadwal, users can set `interested`, `fix`, `declined`, `cancelled` and `paid_claimed`; `awaiting_payment`, `confirmed` and `lapsed` are set by the operator. Re-joining a schedule updates the same participation row instead of creating duplicates.
→ `src/lib/jadwal/transitions.ts`

**Every schema change is a migration.**
11 timestamped migrations, from the MVP schema to schedule capacity, applied the same way locally and in production.

## How it was built

The project is built through a multi-agent workflow on top of Claude Code, kept in [`factory/`](factory/) and [`.claude/`](.claude/):

```
feature → spec-writer → builder → 4 parallel reviews (security · UX · UI · code)
        → back to builder on any change request (max 2 rounds)
        → approver → merge, or escalate to me
```

Each backlog item ([`factory/backlog.md`](factory/backlog.md)) becomes one branch and one pull request with a task code (`fe-004`, `be-067`, …). A local dashboard (`factory/dashboard.html`) shows every job, its reviews and a live preview link, and anything the approver can't decide waits for my review. 67 pull requests have been merged this way.

## Run it locally

Prerequisites: Node.js 20+, [Supabase CLI](https://supabase.com/docs/guides/cli), Docker.

```bash
git clone https://github.com/carissafarry/umrahub && cd umrahub
npm install

supabase start               # local Postgres + Auth
supabase db reset            # apply migrations and seed data
cp .env.example .env.local   # fill NEXT_PUBLIC_SUPABASE_URL / ANON_KEY from `supabase status`

npm run dev                  # http://localhost:3000
```

Google sign-in needs a Google OAuth client: enable the Google provider in your Supabase project (or under `[auth.external.google]` in `supabase/config.toml` for the local stack).

## Tests

```bash
npm test             # Vitest: actions, queries, validation, components
supabase test db     # pgTAP: RLS, constraints, seed data
npm run typecheck
npm run lint
```

## Status

| Area | State |
|---|---|
| Onboarding and trip creation | ✅ Done |
| Trip checklist, step guides, progress | ✅ Done |
| Budget with city overrides and trip legs | ✅ Done |
| Community notes, votes, content flags | ✅ Done |
| In-app notifications | ✅ Done |
| Provider profiles and catalogue | ✅ Done |
| Jadwal: schema, search loader, seat capacity | ✅ Done |
| Jadwal: search page, join flow, payment proof upload | 🚧 In progress |
| Shared trips (more than one member) | ⏳ Planned |

## Repository layout

```
src/app/            routes: onboarding, dashboard, trips, steps, penyedia (providers), notifications
src/lib/            domain logic per feature (trips, steps, jadwal, dashboard, …) with tests next to it
src/components/     UI, one folder per feature
supabase/           migrations, pgTAP tests, config
messages/           id / en translations
factory/            multi-agent build pipeline, backlog and dashboard
```
