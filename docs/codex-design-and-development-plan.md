# Personal Codex — Design & Development Plan

A single-user catalogue for everything you love: media, food, places, and experiences. This document is the seed plan for development. It is written to be dropped into the repo root and referenced by Claude Code (link it from `CLAUDE.md`).

---

## 1. Product Vision

**Problem statement:** The negative feeling of rediscovering something you loved but forgot. The product is a *memory prosthetic for taste* — a private, unified record of everything you've enjoyed (or disliked), searchable and browsable across every domain of your life.

**Product principles:**

1. **One catalogue, many shapes.** Movies, manga, recipes, and restaurants are all "items" with different metadata. The core model must never assume "media."
2. **Zero social surface.** No followers, no sharing, no public profiles. This simplifies auth, privacy, and UI enormously — lean into it.
3. **Capture friction near zero.** Logging something should take under 10 seconds: search → tap → rate. If logging is a chore, the catalogue dies.
4. **Metadata is borrowed, opinion is owned.** External APIs provide titles, covers, and credits. Your ratings, notes, tags, and dates are the actual product and must survive any provider disappearing.
5. **Modular by construction.** Adding "Board Games" or "Hiking Trails" later should mean adding a category config + optional provider adapter, not a schema migration marathon.

**Core use cases (v1 targets):**

- Log + rate anything, across all categories
- "Hall of Fame" view: most-loved items side by side across categories
- Tagging (e.g., `japan-2025`, `with-sarah`, `rainy-day`) with tag-based browsing
- Backlog / wishlist per category ("Want to watch/play/read/visit")
- Recommendations seeded from ratings (v1: provider-powered; v2: embeddings)

---

## 2. Domain Model (the modularity core)

This is the most important architectural decision. Use a **generic item spine + per-category schema in JSONB**, not one table per media type.

### Entities

**`categories`** — user-configurable registry of what kinds of things exist.
- `id`, `slug` (`movies`, `tv`, `anime`, `manga`, `games`, `books`, `comics`, `recipes`, `restaurants`, `activities`)
- `display_name`, `icon`, `color`
- `provider` (nullable — which metadata adapter to use, e.g. `tmdb`, `anilist`, `igdb`, `openlibrary`, `google-places`, or `manual`)
- `metadata_schema` (JSONB — a Zod-compatible JSON Schema describing category-specific fields; drives dynamic forms for manual categories)
- `verb` (`watch`, `read`, `play`, `cook`, `visit`, `do`) — powers copy like "Want to **cook**"

**`items`** — the canonical thing (one row per movie/book/restaurant, regardless of how many times you log it).
- `id`, `category_id`
- `title`, `original_title`, `release_year`
- `cover_url`, `backdrop_url`
- `description`
- `external_source` + `external_id` (e.g. `tmdb:603`) — unique together; enables re-sync and dedupe
- `metadata` (JSONB — director, ISBN, platform, cuisine, ingredients, address, lat/lng… shaped by the category's schema)
- `search_vector` (tsvector, generated column) for full-text search
- `embedding` (vector(1536), nullable) — added in Phase 4 for recommendations

**`entries`** — your relationship to an item (the Letterboxd "diary" concept, generalized).
- `id`, `item_id`
- `status` (`wishlist` | `in_progress` | `completed` | `abandoned` | `on_hold`)
- `rating` (numeric 0.5–5.0 in half steps; nullable)
- `liked` (boolean — a fast "heart" independent of the score)
- `review` (text, markdown)
- `started_at`, `finished_at` (dates; nullable — a restaurant visit only needs one)
- `is_rewatch` / `times_experienced`
- `progress` (JSONB — episode/page/chapter counters where relevant)

**`tags`** — flat, user-created. `id`, `name`, `slug`, `color`, optional `kind` (`trip`, `person`, `mood`, `place`, `misc`).

**`entry_tags`** — join table. Tags attach to *entries*, not items, because "watched in Japan" describes an experience, not the film.

**`lists`** + **`list_items`** — ordered, cross-category collections ("Comfort media", "Tokyo 2026 plan"). `list_items` has `position` and optional `note`.

### Why this shape

- **Cross-category queries are trivial:** "top rated everything" is one query over `entries JOIN items`, no UNION of ten tables.
- **New categories are data, not code:** insert a `categories` row with a `metadata_schema`; the UI renders forms from the schema. Only categories with an external provider need code (an adapter).
- **JSONB is safe here** because category-specific fields are display/filter data, not relational join keys. Add GIN indexes on `metadata` paths you filter by (e.g. `metadata->>'platform'`).

### Supabase specifics

- Single-user, but still enable **RLS** with `user_id = auth.uid()` on every table. It costs nothing and means you never leak data if a URL escapes, and it future-proofs a "household" mode.
- Use **Supabase Auth** with just your account (disable signups after creating yours).
- Use **Supabase Storage** for cached cover images — TMDB/IGDB allow hotlinking but Open Library and manual categories won't always; cache covers on ingest so nothing ever 404s.
- Manage schema with **migrations from day one** (`supabase migration new …` locally, or Drizzle if you prefer TypeScript-native migrations). Never click-ops the schema in the dashboard.

---

## 3. Metadata Provider Layer (adapter pattern)

Define one interface; every provider implements it:

```ts
interface MetadataProvider {
  slug: string;                                  // 'tmdb'
  search(query: string): Promise<ExternalSearchResult[]>;
  getDetails(externalId: string): Promise<NormalizedItem>;  // maps to items row shape
  getSimilar?(externalId: string): Promise<ExternalSearchResult[]>; // powers v1 recs
}
```

All provider calls run in **Next.js Route Handlers / server actions** (keys stay server-side; Vercel env vars). Cache search results with `unstable_cache`/`fetch` caching to respect rate limits.

**Recommended providers per category:**

| Category | Provider | Notes |
|---|---|---|
| Movies & TV | **TMDB** | Free key, excellent images, `/similar` + `/recommendations` endpoints |
| Anime & Manga | **AniList** (GraphQL) | One API for both; rich tags/genres; generous unauthenticated rate limit. (Jikan/MAL as fallback.) |
| Video Games | **IGDB** | Requires a Twitch developer app (client-credentials token). Best coverage + cover art. RAWG is the no-auth fallback. |
| Books | **Open Library** + **Google Books** | Open Library for ISBN/covers, Google Books to fill gaps in descriptions |
| Comics (western) | **Comic Vine** | Free key, request-rate limited — cache aggressively |
| Restaurants | **Google Places API** | Name/address/photos/cuisine. Costs money at scale but personal use fits free tier. Manual entry fallback. |
| Recipes | **Manual + URL import** | Parse schema.org/Recipe JSON-LD from any recipe URL (most food sites embed it) — near-free "provider" |
| Activities | Manual | Schema-driven form only |

Design rule: **the app must work with providers down.** Every category supports manual creation; provider data only pre-fills.

---

## 4. Tech Stack

- **Next.js 15 (App Router) + TypeScript** on Vercel — server components for browse pages, server actions for mutations, route handlers for provider proxying.
- **Supabase** — Postgres, Auth, Storage, and later `pgvector`.
- **Drizzle ORM** (or supabase-js + generated types) — Drizzle recommended: typed schema in code, migrations in git, works cleanly with Claude Code.
- **Tailwind CSS v4 + shadcn/ui** — component base you own and restyle (see §7).
- **TanStack Query** for client-side search/autocomplete states; server components for everything read-heavy.
- **Zod** — validate provider responses *and* generate manual-entry forms from category `metadata_schema`.
- **Recommendations:** v1 = provider `getSimilar` on your 4.5–5★ items, deduped against your catalogue, weighted by your rating. v2 = `pgvector`: embed `title + description + genres + your review`, build a "taste vector" per category (rating-weighted mean of liked-item embeddings), cosine-search unseen items. v3 (optional) = a small Claude API call that takes your top 20 items in a category and asks for candidates, which you then resolve against the provider — surprisingly good and trivially cheap at personal scale.
- **Search:** Postgres full-text (`search_vector`) with trigram (`pg_trgm`) fallback for typos. No external search service needed at this scale.

---

## 5. Development Phases

**Phase 0 — Foundation (1–2 sessions)**
Repo scaffold, Supabase project + local CLI, auth (single account, signups disabled), CI on Vercel, base schema migration (categories, items, entries, tags, lists), seed the default categories, `CLAUDE.md` written (see §6).

**Phase 1 — Log & Rate MVP (the moment it becomes useful)**
Global search bar → TMDB adapter only → item detail page → quick-log sheet (status, rating, liked, date, tags) → "Recently logged" home. *Ship with one provider working end-to-end before adding more.*

**Phase 2 — Multi-category + browse**
AniList, IGDB, Open Library adapters. Category browse pages with filters (status, rating, year, tags). Backlog/wishlist views. Manual-entry form driven by `metadata_schema` (unlocks recipes/restaurants/activities immediately, even before their providers).

**Phase 3 — The payoff views**
Hall of Fame (cross-category favorites wall), tag pages ("everything from `japan-2025`"), lists, stats (items per year, rating distributions, streaks). This phase is where the product delivers on the original problem.

**Phase 4 — Recommendations & polish**
Provider-similar recs → pgvector taste model. CSV import (Letterboxd/Goodreads export importers — you almost certainly have history to migrate). Image caching job. PWA manifest so it installs on your phone (fast mobile logging matters more than anything).

**Phase 5 — Codex expansion**
Google Places restaurant adapter, recipe JSON-LD importer, "year in review" page.

---

## 6. Claude Code Setup: Tools & Skills

(Verify current details at https://docs.claude.com/en/docs/claude-code/overview — features evolve quickly.)

### `CLAUDE.md` (repo root)
The highest-leverage artifact. Include: this plan's location, stack decisions and *why* (so Claude doesn't relitigate them), the domain-model invariants ("never create per-category tables", "tags attach to entries", "all provider calls server-side"), migration workflow, and commands (`pnpm dev`, `pnpm db:migrate`, `pnpm test`).

### MCP servers to connect
- **Supabase MCP server** — lets Claude Code inspect schema, run SQL, and manage migrations against your project directly instead of you copy-pasting.
- **Vercel MCP server** — deployment status, env vars, logs.
- **Playwright MCP (or Claude in Chrome)** — lets Claude actually look at the UI it builds and self-correct visually; disproportionately useful for the design phases.
- **Context7 or similar docs MCP** (optional) — current docs for Next.js/Drizzle/shadcn reduce hallucinated APIs.

### Custom project skills to create (`.claude/skills/`)
Skills are reusable instruction folders Claude Code loads when relevant — write one whenever you notice yourself re-explaining a pattern:

1. **`provider-adapter`** — the `MetadataProvider` interface, normalization rules, rate-limit/caching conventions, and one gold-standard example (TMDB). Adding a new provider becomes "read the skill, implement the interface."
2. **`db-migrations`** — your migration workflow, RLS policy template, naming conventions, and the "JSONB not new tables" rule.
3. **`ui-system`** — your design tokens, component conventions, and the brand rules from §7, so every screen Claude builds stays on-system. Seed it with the token file from your brand phase.
4. **`category-config`** — how to add a new category end-to-end (row + schema + verb + optional adapter), with a checklist.

### Workflow habits
- Use **plan mode** for anything touching the schema; approve the plan before edits.
- One phase-item per session/branch; keep sessions scoped.
- Ask Claude Code to write **a few integration tests per adapter** (mocked fixtures) — providers change response shapes and this catches it.

---

## 7. Brand & UI Design Plan

### Brand concept

Working name direction: something evoking a private archive — **Codex**, **Ledger**, **Ex Libris**, **Commonplace** (after the commonplace book, the centuries-old personal practice of recording everything worth remembering — this is genuinely what you're building and is a strong naming/story anchor).

**Brand personality:** a private library, not a social feed. Calm, dense with your own history, slightly bookish, precise. The anti-Letterboxd in tone: nothing performative, everything archival.

### Design direction

The catalogue's real asset is **cover art** — hundreds of posters, book jackets, game covers, and food photos of things you love. The UI's job is to be the quiet gallery around them:

- **Dark, desaturated base** (covers are colorful; the chrome shouldn't compete). Think charcoal/ink, not pure black.
- **One signature element** — recommendation: the **Hall of Fame wall** as the home screen: a dense, softly animated mosaic of your top-rated covers across all categories. It's the product thesis (your taste, unified) rendered as UI, and it's the screen that solves your original problem every time you open the app.
- **Typography with a point of view:** a slightly literary display face for headings (evoking the "codex" idea) paired with a clean UI sans for data. Avoid the default Inter-everywhere look. Candidates to explore: a serif/slab display (e.g., Fraunces, Source Serif, or a book-ish slab) + a workhorse sans (e.g., a grotesque) + a mono for metadata labels (year, runtime, ISBN) — mono metadata is a cheap, distinctive archival touch.
- **Category identity via color accents, not layouts:** each category gets an accent hue used in chips, icons, and rating stars; layouts stay identical so the app feels like one system.
- **Half-star ratings rendered beautifully** — the rating control is your most-touched component; make it the most polished one.

### Process (leveraging Claude Skills)

1. **Brand sprint with the `frontend-design` skill.** In Claude Code, explicitly invoke the frontend-design skill and give it a real brief: subject (private cross-media catalogue), audience (you), the single job of the home page (instantly remind you what you love). Ask for 2–3 distinct directions as token systems — palette (4–6 named hexes), type pairing, layout concept, and one signature element each — *before any code*. Reject anything that looks like a generic SaaS template; iterate at the token level where changes are cheap.
2. **Freeze tokens into code.** Chosen direction becomes `tokens.css` / Tailwind theme + a `/styleguide` route rendering colors, type scale, spacing, and core components. This page becomes the reference for every future session.
3. **Bake it into the `ui-system` skill** (§6) so the brand survives across sessions — this is the step most people skip and the reason AI-built UIs drift.
4. **Build on shadcn/ui, restyled.** shadcn gives you owned, accessible primitives (dialog, command palette, form, sheet); your tokens make them yours. The **command palette (`⌘K`)** should be the global search/quick-log entry point — it fits the archival brand and the "10-second logging" principle.
5. **Reference points for taste-setting:** Letterboxd (density + poster grids), Literal.club (bookish calm), Mobbin (mobbin.com) for real SaaS pattern references, and Radix/shadcn docs for accessible component behavior. Share screenshots of anything you like with Claude Code — visual references beat prose descriptions.
6. **Visual QA loop:** with Playwright MCP connected, have Claude screenshot each new screen at mobile + desktop widths and critique against the styleguide before you review.

### Quality floor (non-negotiables)

Responsive to mobile first (logging happens on your phone), keyboard-navigable command palette, visible focus states, reduced-motion respected, empty states that invite action ("Your backlog is empty — search for something you've been meaning to watch"), and skeleton loaders on every provider-backed view.

---

## 8. Risks & Decisions Log

- **Provider TOS:** TMDB requires attribution; IGDB requires Twitch auth token refresh; Google Places has billing — set a budget alert. Cache covers to Storage to avoid hotlink rot.
- **Rating semantics:** decide early whether 5★ means "masterpiece" or "personal favorite" — the recommendation engine inherits this meaning. Suggestion: `rating` = quality, `liked` = personal resonance; recs weight `liked` heavily.
- **Scope trap:** stats, imports, and recs are all fun; none matter until Phase 1 logging feels effortless. Protect Phase 1.
- **Data ownership:** add a one-click JSON/CSV export early (Phase 2). It's your taste memory; it should never be trapped.
