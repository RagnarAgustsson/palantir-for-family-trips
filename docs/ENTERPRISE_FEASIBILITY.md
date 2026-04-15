# Enterprise Feasibility Analysis

An assessment of turning `palantir-for-family-trips` into an enterprise product
with a backend, mobile support, live user location, expense calculations, and
group chat.

## TL;DR

The UI is a strong head start — roughly **25–35% of a v1 enterprise product by
surface area**. The architecture, however, is single-user and browser-only. The
missing pieces (backend, auth, realtime, mobile) are the bulk of the real work.
Expect a meaningful rewrite of the data and state layers, not a simple port.

## 1. Licensing

- The repo is **MIT-licensed** (see `LICENSE`, copyright 2026 Andrew Jiang).
  You can fork, modify, relicense derivative work, close-source it, and sell it
  commercially. The one obligation is preserving the MIT copyright and license
  text in substantial copies.
- Runtime dependencies are all permissive (React, Vite, Tailwind, Framer Motion,
  Lucide, clsx, tailwind-merge, `@googlemaps/js-api-loader` — all MIT).
- **The non-obvious risk is the Google Maps JS API**, not a license issue but a
  usage-and-terms one: it is billed per map load and its Terms of Service
  restrict caching, redistributing, or using map data outside Google Maps. For
  an enterprise product, evaluate **Mapbox GL JS** (BSD-3) or **MapLibre GL**
  (BSD-3, fully open) as alternatives to avoid per-tenant cost scaling and ToS
  friction.

## 2. Codebase shape (what you are inheriting)

- ~11.7k lines of source code, highly concentrated:
  - `src/App.jsx` — **4,940 lines** (shell, timeline, overlays, all six views)
  - `src/tripModel.js` — **2,721 lines** (seed data, helpers, mutation logic)
  - `src/CommandMap.jsx` — **2,682 lines** (route rendering, playback, markers)
  - Everything else is small (`InspectorRail.jsx` 788, `tripData.js` 370,
    `weather.js` 181, plus a 25-line persistence hook).
- State lives entirely in `localStorage` via `src/usePersistedTripState.js`. No
  server, no auth, no multi-user sync.
- The trip document is a single seeded shape tightly coupled to one family
  weekend. Generalizing it (multi-trip, multi-tenant, arbitrary participants)
  is a day-one concern.

**Implication:** Before adding features, plan to split `App.jsx` into routed
feature modules. Adding chat, live location, and realtime sync on top of a
5k-line component will be painful.

## 3. Requirement-by-requirement

### 3.1 Database / keep all plans

- **Today:** `localStorage` only (`src/usePersistedTripState.js:3`).
- **Need:** a multi-tenant persistence layer — organizations → workspaces →
  trips → participants/entities.
- **Fastest path:** Supabase or Firebase (auth + Postgres/Firestore + realtime
  + row-level security in one). Swap `usePersistedTripState` for a
  server-backed hook and you have v0.
- **Enterprise path:** Postgres + a proper API (NestJS, FastAPI, or Rails) +
  migrations + backups + point-in-time recovery + per-tenant encryption keys
  if customers require it.
- **Effort:** Large. This is the foundation for everything else.

### 3.2 Mobile support

- **Today:** The README explicitly states the app is "optimized for desktop
  and large-screen dashboard vibes." The 12-column dense grid in `DESIGN.md`
  assumes wide viewports.
- **Two paths:**
  1. **Responsive web** — rework layouts to stack/collapse under ~768px.
     Cheapest, but the information-dense Palantir aesthetic *fights* small
     screens; you will end up with a different UI, not a shrunken one.
  2. **Native app (React Native / Expo)** — required if you want reliable
     **background location** (iOS will aggressively suspend web geolocation)
     and push notifications for chat.
- **Recommendation:** Responsive web for v0 + v1, Expo app for v2 once
  location and chat are proven.
- **Effort:** Medium for responsive; Large for native.

### 3.3 Live user location

- **Today:** Only static seeded positions in `src/tripData.js:29` (e.g.,
  `MAP_POINTS`, `MAP_ROUTES`). Nothing reads `navigator.geolocation`.
- **Need:**
  - Foreground: `navigator.geolocation.watchPosition` → debounce → POST to
    backend → fan out over WebSocket/Server-Sent Events to other members.
  - Background: platform-specific. iOS Safari won't deliver background
    location to a web app in any reliable way — this forces a native app.
  - Consent UX: explicit opt-in per trip, visible "sharing" indicator,
    one-tap pause, automatic stop when trip ends.
  - Retention: minutes-to-hours, not indefinite. Auto-purge.
- **Compliance:** Precise location is **sensitive PII** under GDPR and
  CCPA/CPRA. You need lawful basis, DPA with customers, a retention policy,
  deletion API, and (for EU customers) likely an EU data region.
- **Effort:** Medium for foreground web; Large for robust background + full
  compliance posture.

### 3.4 Expenses calculations

- **Today:** A static list (`INITIAL_EXPENSES` in `src/tripData.js:305`) with
  `payer`, `amount`, `split` as free-text strings and a `settled` boolean.
  There is **no math, no settlement engine**.
- **Need (v1):**
  - Structured splits: equal, shares, percentages, itemized.
  - Multi-currency with FX at time of expense (Soléy's `get_exchange_rates`
    style data, or Wise/OpenExchangeRates).
  - Settlement graph minimization (the Splitwise algorithm — reduces N×N
    pairwise debts to the minimum set of transfers).
  - Receipt upload + OCR (optional, nice to have).
  - Exports: CSV and a PDF expense report for reimbursement.
- **Effort:** Medium. Well-understood problem with reference algorithms.

### 3.5 Group chat

- **Today:** Nothing. Grepping for `chat`/`message` returns zero feature
  hits.
- **Build vs. buy:**
  - **Buy** — Stream Chat, Sendbird, or Ably. You get realtime, moderation,
    unread counts, typing indicators, read receipts, push, and SDKs for web
    and native in days. Costs scale with MAU.
  - **Build** — WebSocket server (or managed pub/sub like Ably/Pusher),
    message store, outbox pattern for delivery, push via APNs/FCM, attachment
    storage. Expect months, not weeks, to reach parity.
- **Recommendation:** Buy for v1. Revisit build only if chat becomes a core
  differentiator.
- **Effort:** Medium if you buy; Large if you build.

## 4. Enterprise-only work the repo does not hint at

These are not in your list but are non-negotiable for most enterprise buyers:

- **Identity:** SSO (SAML 2.0 + OIDC), SCIM user provisioning, domain capture.
- **Authorization:** RBAC at minimum (owner / admin / member / viewer);
  consider ABAC for larger customers. Audit logs for every write.
- **Multi-tenancy:** Schema isolation strategy (shared schema with tenant_id
  is simplest; separate schemas or databases for regulated customers).
- **Observability:** Structured logs, traces (OpenTelemetry), metrics,
  uptime SLO, on-call.
- **Security:** CSP, dependency scanning (Dependabot/Snyk), pentest, SOC 2
  Type II. SOC 2 alone is 6–12 months to achieve from scratch.
- **Privacy / compliance:** GDPR, CCPA/CPRA, DPAs, subprocessor list,
  breach notification, data residency for EU customers. **Location data
  raises the bar significantly.**
- **Admin surface:** Admin console, billing (Stripe), customer support
  tools, impersonation with audit trail.
- **Accessibility:** WCAG 2.1 AA. The dense dark-mode UI likely has
  contrast and focus-visible issues today — audit early.

## 5. Suggested phasing

### v0 — Proof it works multi-user (small team, weeks)
- Swap `localStorage` for Supabase (auth + Postgres + realtime + RLS).
- Replace seeded trip with a per-user trip document.
- Responsive pass on the main layout.
- Ship to a handful of friendly design partners.

### v1 — Real product (core team, months)
- Proper split/expense engine with settlement minimization.
- Group chat via Stream or Ably.
- Foreground live-location sharing with consent UX.
- Invites, basic RBAC, org/workspace model.
- CI, error tracking (Sentry), logs, basic SLO.

### v2 — Enterprise-ready (larger team)
- Native mobile app (Expo) for background location and push.
- SSO + SCIM, audit logs, admin console.
- SOC 2 Type II engagement, DPAs, privacy review.
- Billing, plans, self-serve org provisioning.
- Mapbox/MapLibre migration if Google Maps cost scales poorly.

## 6. What not to carry forward as-is

- **Do not build on top of `App.jsx` at 4,940 lines.** Split it into routed
  feature modules (itinerary, stay, meals, activities, expenses, families,
  map, chat, location) before adding anything new.
- **Do not keep the tightly-seeded trip shape in `tripData.js` and
  `tripModel.js`.** Generalize the schema early: a Trip has many
  Participants, many Days, many Entities (meals, activities, expenses,
  messages, location pings). Otherwise every new feature fights the model.
- **Reconsider Google Maps** for the enterprise tier due to ToS and
  per-load cost under multi-tenant scale.

## 7. Rough effort summary

| Area | Today | Effort to enterprise-grade |
|---|---|---|
| Licensing | MIT, clean | Trivial |
| UI surface | Strong desktop UI | Medium (responsive) / Large (native) |
| DB + backend | None | Large |
| Auth + RBAC | None | Large |
| Live location | None | Medium (fg) / Large (bg + compliance) |
| Expenses | Display only | Medium |
| Group chat | None | Medium (buy) / Large (build) |
| SSO / SCIM / audit | None | Large |
| Compliance (SOC 2, GDPR) | None | Large, long calendar time |

**Net:** the UI is reusable and the Palantir aesthetic is a real
differentiator. Everything behind it is effectively greenfield. That is
normal for this kind of transition and is not a reason to avoid it — but
scope and staffing should reflect it.
