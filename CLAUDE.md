# CLAUDE.md — Personal Codex

A single-user, private catalogue for everything the user loves: movies, TV, anime, manga, games, books, comics, recipes, restaurants, and activities. A "memory prosthetic for taste."

**The full design & development plan lives at [`docs/codex-design-and-development-plan.md`](docs/codex-design-and-development-plan.md). Read it before any substantial work. This file summarizes the rules; the plan is the source of truth for details.**

---

## Objectives

1. **Capture friction near zero** — logging something (search → tap → rate) must take under 10 seconds. Everything else is secondary until this feels effortless.
2. **One catalogue, many shapes** — all categories are "items" on a single generic spine. The core model must never assume "media."
3. **Opinion is owned, metadata is borrowed** — ratings, notes, tags, and dates are the real product and must survive any external provider disappearing.
4. **The payoff is the Hall of Fame** — a cross-category wall of the user's most-loved things, solving the "I forgot I loved this" problem.

## Scope

- **In scope (v1):** log + rate across categories, Hall of Fame, tags, backlog/wishlist, lists, provider-powered recommendations, CSV import, PWA.
- **Out of scope, permanently:** anything social. No followers, no sharing, no public profiles, no multi-tenant complexity beyond RLS.
- **Scope trap warning:** stats, imports, and recommendations are fun but none matter until Phase 1 logging works end-to-end. Protect Phase 1. Ship one provider (TMDB) fully before adding more.
- Follow the development phases in §5 of the plan. One phase-item per session/branch; keep sessions scoped.

## Tech stack (decided — do not relitigate)

| Layer | Choice | Why |
|---|---|---|
| Framework | Next.js 15 (App Router) + TypeScript, on Vercel | Server components for browse pages, server actions for mutations, route handlers for provider proxying |
| Database | Supabase (Postgres, Auth, Storage; pgvector later) | Single vendor for DB/auth/storage; personal-scale free tier |
| ORM | Drizzle | Typed schema in code, migrations in git |
| Styling | Tailwind CSS v4 + shadcn/ui (restyled with our tokens) | Owned, accessible primitives |
| Client data | TanStack Query (search/autocomplete only) | Everything read-heavy stays in server components |
| Validation | Zod | Validates provider responses *and* drives dynamic manual-entry forms from `metadata_schema` |
| Search | Postgres full-text (`search_vector`) + `pg_trgm` | No external search service at this scale |

## Domain-model invariants (never violate)

- **Never create per-category tables.** New categories are a `categories` row + JSONB `metadata_schema`, not a schema migration. Generic spine: `categories` → `items` → `entries`, plus `tags`, `entry_tags`, `lists`, `list_items`.
- **Tags attach to entries, not items** — "watched in Japan" describes an experience, not the film.
- **`items` are canonical** (one row per thing); `entries` hold the user's relationship (status, rating 0.5–5.0 half-steps, `liked` boolean, review, dates, progress).
- **Rating semantics:** `rating` = quality, `liked` = personal resonance; recommendations weight `liked` heavily.
- **`external_source` + `external_id` are unique together** — enables re-sync and dedupe.
- **RLS on every table** (`user_id = auth.uid()`), even though single-user. Signups disabled after the one account exists.
- **Migrations from day one** (Drizzle, committed to git). Never click-ops schema in the Supabase dashboard.

## Provider rules

- All providers implement the single `MetadataProvider` interface (`search`, `getDetails`, optional `getSimilar`) — see plan §3.
- **All provider calls run server-side** (route handlers / server actions). API keys never reach the client.
- **The app must work with providers down.** Every category supports manual creation; provider data only pre-fills.
- Cache provider responses (respect rate limits); cache cover images to Supabase Storage on ingest so nothing 404s.
- Write a few integration tests per adapter (mocked fixtures) — providers change response shapes.

## UI & design rules

- **MANDATORY: run all UI and design changes through the `impeccable` skills.** Any task that designs, builds, redesigns, polishes, critiques, or otherwise touches the frontend must invoke the relevant `impeccable` skill before writing UI code. For brand-new interface builds, pair it with the `frontend-design` skill. No exceptions for "small" tweaks.
- Brand: a private library, not a social feed — calm, archival, slightly bookish. Dark desaturated chrome (charcoal/ink, not pure black) so cover art carries the color.
- Typography: literary display face for headings + clean UI sans for data + mono for metadata labels. No Inter-everywhere defaults.
- Category identity via color accents only — layouts stay identical across categories.
- Once the brand sprint lands, tokens are frozen in `tokens.css` / Tailwind theme with a `/styleguide` route; every screen must stay on-system. Iterate at the token level, not per-screen.
- The command palette (⌘K) is the global search + quick-log entry point.
- Quality floor (non-negotiable): mobile-first responsive, keyboard-navigable, visible focus states, `prefers-reduced-motion` respected, inviting empty states, skeleton loaders on every provider-backed view.
- The half-star rating control is the most-touched component — make it the most polished one.

## Workflow

- **Use plan mode for anything touching the database schema**; get the plan approved before edits.
- Commands (once scaffolded): `pnpm dev`, `pnpm db:migrate`, `pnpm test`.
- Add a one-click JSON/CSV export early (Phase 2) — the user's taste memory must never be trapped.
- Watch provider TOS: TMDB requires attribution; IGDB needs Twitch token refresh; Google Places has billing (set a budget alert).
