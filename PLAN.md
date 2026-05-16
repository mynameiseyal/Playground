# Kids Money App — Plan

Working name: **TBD** (placeholder: `kids-money`).
Branch: `kids-money-app`.
Status: planning only, no code yet.

## North star

A family money tracker that is:
1. **Free forever** with no card-on-file, ever. No paywalls, no analytics on family data.
2. **Hebrew-first, English-second.** RTL layout designed from the start, not bolted on.
3. **Designed fresh**, not a Bomad clone. Bomad's data model is a useful skeleton; its UX is not a reference.
4. **Local-first.** Works offline, syncs when online. The phone is the source of truth for unsynced state.
5. **Server-enforced authorization.** Subscription/role rules live in Postgres RLS, not in client JS that anyone can override.

## What we inherit from the Bomad reverse-engineering

Kept in this repo (small text files, see `bomad/analysis/`):

| File | Use |
|---|---|
| `bomad/analysis/endpoints.txt` | Reference for what 3rd parties Bomad talks to — none of which we'll use |
| `bomad/analysis/skus.txt` | The Google Play SKUs Bomad ships — none of which we'll have |
| `bomad/analysis/meteor_calls.txt` | The DDP method names — useful only as a feature checklist |
| `bomad/analysis/billing_checks.txt` | Documents Bomad's pro-gate field (`isPro`) — kept as anti-pattern reminder |

Kept locally (gitignored): full APK, decompiled APK, pretty-printed JS bundle, captured DDP session, Frida tooling. Available if we need to look something up later but never shipped.

Knowledge derived from those artifacts is documented in two canvases (outside the repo):
- `~/.cursor/projects/.../canvases/bomad-re-analysis.canvas.tsx` — architecture overview
- `~/.cursor/projects/.../canvases/bomad-app-logic.canvas.tsx` — data model, app logic, monetization breakdown

## MVP scope decision (proposed — confirm before building)

### In

- Sign up + log in (email + magic link, no password).
- Create a family (one parent, one+ children).
- Each child has one or more **wallets** (categories: spending, savings goal, etc.).
- Parent can **add money / deduct money** (a transaction) on any wallet.
- Parent can **transfer** between two wallets (atomic two-leg txn).
- Each wallet shows: balance, transaction history, optional goal.
- Child has a read-only view of their own wallets.
- Hebrew + English UI with RTL layout switching.
- PWA installable on mobile and desktop.

### Out (v2 or never)

- Recurring transactions / automated allowances (v2 — RFC needed for schedule format).
- Multi-currency / FX (v2).
- Real debit cards / external accounts (never — out of scope and regulatory).
- Push notifications (v2 — needs platform decision first).
- Native Android/iOS apps (v2 — start as PWA).
- Analytics, A/B tests, paywalls (never).
- Blog feed, short videos, ratings prompt, OneSignal (never — these were Bomad's monetization plumbing).

## Tech stack (proposed — confirm before building)

| Layer | Choice | Why | Free? |
|---|---|---|---|
| App framework | Next.js 15 (App Router, RSC) | SOTA React, edge-friendly, great PWA support | Yes |
| Hosting | Vercel Hobby | Zero-config Next.js, no card | Yes, no card |
| Database | Supabase Postgres (Free) | Real Postgres + Row-Level Security + Realtime + Auth in one | Yes, no card. 500MB DB / 50k MAU |
| ORM | Drizzle | Type-safe, lightweight, plays well with Supabase | OSS |
| Auth | Supabase Auth (email magic link) | No passwords, no card flows | Yes |
| Realtime | Supabase Realtime channels | Replaces Meteor DDP, much lighter | Yes |
| UI | Tailwind v4 + shadcn/ui + Radix primitives | Owned components, accessible, RTL-friendly | OSS |
| Icons | Lucide | OSS, tree-shakeable | OSS |
| Forms | React Hook Form + Zod resolver | Type-safe forms | OSS |
| State (server) | TanStack Query | Caching, optimistic updates | OSS |
| State (client) | Zustand (only if needed) | Lightweight | OSS |
| i18n | next-intl | App Router-native, ICU MessageFormat | OSS |
| Validation | Zod | Shared client/server schemas | OSS |
| Linting/Format | Biome | Faster than ESLint+Prettier | OSS |
| Testing | Vitest (unit), Playwright (e2e) | Standard | OSS |
| Error tracking | Sentry Free | 5k errors/month | Yes, no card needed for free tier |
| Mobile (later) | Capacitor wrapping the same Next app, or stay PWA | Reuse the entire web codebase | OSS |

Avoided:
- Mixpanel, Firebase, OneSignal (Bomad uses them — privacy + cost concerns).
- Clerk (asks for card at scale).
- Vercel KV / Postgres add-ons (would lock us into Vercel).
- Cordova (deprecated).

## Repo structure (proposed)

Starting flat — no monorepo until we actually need a second deployable.

```
Playground/
├── PLAN.md                ← this file
├── README.md              ← project overview, setup steps (added before first code)
├── .gitignore             ← already added
├── bomad/                 ← reference material, gitignored binaries
└── app/                   ← the Next.js app (created in step 1 of implementation)
    ├── src/
    │   ├── app/           ← App Router routes
    │   ├── components/    ← UI components
    │   ├── lib/           ← Drizzle schema, Supabase client, utilities
    │   ├── messages/      ← next-intl message catalogs (en.json, he.json)
    │   └── styles/        ← Tailwind + globals
    ├── drizzle/           ← migrations
    ├── tests/
    └── (config files)
```

If/when we add Capacitor later, we restructure into a monorepo (`apps/web`, `apps/mobile`, `packages/*`).

## Data model (proposed v1)

Designed cleaner than Bomad's. Server-enforced via Supabase RLS.

```sql
-- Family unit
families (
  id uuid PK,
  name text,
  display_currency char(3) default 'ILS',  -- ISO 4217
  locale text default 'he',                 -- 'he' | 'en'
  created_at timestamptz
)

-- Members of a family (parent or child)
members (
  id uuid PK,
  family_id uuid FK → families,
  auth_user_id uuid FK → auth.users  -- nullable: a child may not have their own login
  display_name text,
  role text check (role in ('parent','child')),
  avatar_url text,
  birthday date,
  created_at timestamptz
)

-- A child can have multiple wallets (Bomad's "accounts")
wallets (
  id uuid PK,
  member_id uuid FK → members,
  name text,
  kind text check (kind in ('spending','goal','generic')),
  goal_amount numeric(12,2),         -- only for kind='goal'
  display_order int default 0,
  closed boolean default false,
  created_at timestamptz
)

-- Transactions. Transfers are represented as two rows linked by pair_id.
transactions (
  id uuid PK,
  wallet_id uuid FK → wallets,
  amount numeric(12,2) not null,     -- positive = in, negative = out
  occurred_at timestamptz not null,
  description text,
  tag text,
  pair_id uuid,                      -- for transfers: points to the other leg's id
  status text check (status in ('confirmed','provisional','cancelled')) default 'confirmed',
  created_by uuid FK → members,
  created_at timestamptz,
  deleted_at timestamptz             -- soft-delete
)

create index on transactions (wallet_id, occurred_at desc);
create index on transactions (pair_id) where pair_id is not null;
```

Balance for a wallet = `sum(amount) where status = 'confirmed' and deleted_at is null`.

### RLS policies (sketch)

- Parents: full RW on everything under their `family_id`.
- Children: read-only on their own `members` row, their own `wallets`, and transactions on those wallets.
- No one can update `created_by`, `created_at`, or `pair_id` after insert.

## i18n plan

- Default locale `he-IL`, fallback `en-US`.
- All routes prefixed `/he/...` or `/en/...` (next-intl middleware).
- RTL toggled at `<html dir="rtl">` based on locale.
- Currency formatted with `Intl.NumberFormat(locale, { style: 'currency', currency: family.display_currency })` — Hebrew puts ₪ after the number automatically.
- Tailwind: use logical properties (`ms-4` not `ml-4`) so layout flips automatically.
- Message catalog: `src/messages/{he,en}.json` with ICU placeholders for plurals (Hebrew has its own plural rules — `next-intl` handles them).

## Design direction (high-level — refine before building)

- **Object of focus**: the wallet card. Each wallet is a tactile, large, single-purpose surface.
- **Money visualization**: numeric balance is primary, but goal wallets get a fill bar (progress visible at a glance).
- **Two faces**: parent view is dense (table of recent txns, quick-add). Child view is celebratory and large (one wallet per screen, big numbers, friendly).
- **Color**: one accent color per child (chosen at creation), used throughout that child's screens. Parent UI is neutral.
- **Typography**: Hebrew-friendly font stack. System fonts first to avoid network cost; consider `Heebo` or `Rubik` (both Google Fonts, free, designed for both Latin and Hebrew).
- **Motion**: minimal. A single "money added" celebration when a transaction lands in a child's view.

## Implementation phases (proposed order — do not start yet)

Each phase ends with something runnable. Stop and review between phases.

1. **Scaffold.** Create `app/`, init Next.js 15 + TS strict + Tailwind v4 + Biome. Empty home page with locale routing already working.
2. **Auth.** Supabase project setup (manual, one-time, by you). Magic-link sign-in flow. Sign in → land on `/he/onboarding/family`.
3. **Family + members onboarding.** Wizard: family name → add children. Persists to Supabase. RLS policies in place from day one.
4. **Wallets + transactions.** Wallet CRUD, transaction add/edit/delete with optimistic updates. Realtime channel subscription for live sync between parent devices.
5. **Goal wallets.** Add `kind='goal'` and progress bar. Server-side validation: can't withdraw past zero on a non-loan wallet (configurable).
6. **Transfers.** Two-leg atomic txn via Postgres function with `pair_id`.
7. **Child view.** Different layout. Read-only. Magic-link login per child (or QR scan from parent device).
8. **PWA polish.** Manifest, icons, install prompt, offline shell, install banner.
9. **Hebrew copy pass.** All strings reviewed by a native speaker (you).
10. **Accessibility audit.** Keyboard nav, screen reader labels, contrast, RTL focus order.

## Open questions to resolve before coding

1. **Project name.** Will affect package name, Supabase project name, domain.
2. **Domain.** Free options: `*.vercel.app`, or buy one cheap (~₪40/yr).
3. **Repo location.** Stay in `Playground` or move to a dedicated repo? Recommendation: rename this repo to `kids-money` (or chosen name) and keep `bomad/` as `_research/` until first prod deploy, then archive it.
4. **Currency default.** Hardcode ILS for first version, or per-family choice from day one?
5. **Child login model.** Magic link to a kid's email? QR code from parent's device? Parent-managed PIN? (Bomad uses QR — feels right.)
6. **Multi-parent.** v1 single parent per family, or two from day one? (Cheap to add; affects RLS.)
7. **Currency precision.** Always 2 decimals, or locale-driven? ILS shows 2 decimals; some currencies use 0 or 3.

---

When approved, I switch to implementation phase 1 only. We review after each phase.
