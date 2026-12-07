# Interview reference

Open when: Phase 0 is confirmed and you are asking scoping questions, or when you need the Phase 2 defaults.

### Clone extraction (do this before Phase 1)

When the mode is clone/adapt, turn "a X clone" into a scoped design first:

1. **Objects and roles:** name the reference product's core objects (accounts, rooms, messages, files) and its roles. That is the data model skeleton.
2. **Hard limits:** find the numbers that define the product (room size, file size, retention, rate limits). They drive the capacity math and the cost model.
3. **Promise vs tail:** list the 3-5 features that make the product itself, then the long tail that can be cut. Only the first group is v1.
4. **Difference list:** what the clone changes (scope, deployment, price, compliance, region). The interview asks only about the differences.
5. **Risks you cannot copy:** mechanisms that depend on the reference product's infrastructure or licences. These become red-team items and scale triggers, not silent assumptions.

Put the objects, limits and difference list in Phase 0 so the user corrects them before any question is asked.

---


### Question Format Template

> **A1. [Topic Name] - [Plain-language question]**
> * **A) [Option Name] `[Recommended]`:** [How it works in one sentence + why it fits].
> * **B) [Option Name]:** [How it works in one sentence + when to choose it].
> * **C) [Option Name]:** [How it works in one sentence + trade-off].
>
> Not sure? Say "you decide" and I will use the recommended default on a design choice, or a stated conservative assumption on a fact question (scale, budget, compliance), and label it as an assumption.

Add `(select all that apply)` only to multi-select questions, and drop the `[Recommended]` marker there.

### Batch A - Reality Check (ask unless already answered)

**A1. Scale & Traffic Shape** - roughly how many users, and how spiky is traffic? *(fact - no recommendation)*
* **A) Early / hundreds of users, steady:** fine for an MVP on one small server.
* **B) Thousands of users, moderate bursts:** plan for a cache and async work.
* **C) Hundreds of thousands+, viral flash spikes:** stateless API, queues, rate limits, load testing.

**A2. Availability** - how bad is downtime?
* **A) Best effort:** a few hours a month is fine.
* **B) 99.9%:** about 40 minutes of downtime a month; single region with health checks. This is the sensible floor when the budget allows; say that in prose instead of marking a fact as recommended.
* **C) 99.99%+:** about 4 minutes a month; multi-region, failover and a real budget.

### Batch B - Constraints (ask unless already answered)

**B1. Budget** - what can you spend per month? *(fact - no recommendation)*
* **A) $0-50/mo:** managed free tiers and one deployable.
* **B) $50-500/mo:** managed database, a queue, basic observability.
* **C) $500+/mo:** dedicated infra, on-call, multi-region options.

**B2. Team** - who builds it? *(fact - no recommendation)*
* **A) Solo:** optimize for speed and the fewest moving parts.
* **B) Small team:** parallel workstreams and a shared backlog.
* **C) Team with on-call:** review process and staged rollout.

**B3. Deadline** - by when? *(fact - no recommendation)*
* **A) Weeks:** ship the walking skeleton first.
* **B) Months:** phase the work and keep each phase shippable.
* **C) No hard deadline:** optimize for the design, not the date.

**B4. Data Sensitivity & Compliance** - what data will you touch, and where must it live? *(select all that apply; fact - no recommendation)*
* **A) No personal data, internal only** *(excludes B-D)*
* **B) Personal data (GDPR/CCPA)**
* **C) Payments (PCI)**
* **D) Health or other regulated data (HIPAA and similar)**

### Batch C - Product Shape (ask the relevant ones)

**C1. Tenancy & Access Model** - who owns the data, and who must be isolated from whom?
* **A) Single tenant:** one operator and one data set, e.g., an internal tool.
* **B) Multi-tenant SaaS, shared database with a `tenant_id` `[Recommended for SaaS]`:** many customer organizations; cheapest to operate, with isolation enforced by RLS or a repository guard.
* **C) Multi-tenant with isolated schema or database per customer:** strongest isolation, heavier migrations and cost.
* **D) Single platform, many end users or sellers:** one operator and a shared catalog, role-based access (marketplaces, social apps); no per-tenant isolation.

**C2. Concurrency & Consistency** - can two users clash over the same thing? *(select all that apply)*
* **A) Standard CRUD:** baseline for most screens.
* **B) High contention (seats, inventory, bookings, balances):** add for any resource two users can grab at once.
* **C) Collaborative or live editing:** add only if multiple users edit the same document simultaneously.

Baseline: A; add B for each contended resource; add C only for shared live editing.

**C3. Real-Time & Offline** - does the UI need to update without a refresh, or work offline? *(select all that apply)*
* **A) Standard request/response:** baseline.
* **B) Live updates (SSE first, WebSocket if bidirectional):** add if the UI must update without a refresh.
* **C) Offline-first sync (mobile scanners, field work):** add if it must keep working offline.

Baseline: A; add B for live views; add C for offline use.

**C4. Authentication & Identity** - who logs in, and how? *(select all that apply)*
* **A) Email + password:** baseline; the server hashes passwords, never stores plaintext.
* **B) Social login (Google/GitHub):** OAuth 2.0 Authorization Code + PKCE; never store tokens in `localStorage`.
* **C) Magic link / OTP:** passwordless; needs email or SMS delivery.
* **D) Enterprise SSO (SAML/OIDC):** add when selling to companies.
* **E) API keys / machine-to-machine:** for integrations and internal services.

Baseline: A; add B or C for consumer apps; add D only for B2B; add E if other systems call you.

### Batch D - Conditional (only if they change the design)

**D1. Payments & Integrations** - what touches the outside world? *(select all that apply)*
* **A) None / internal only** *(excludes B-E)*
* **B) Stripe and webhooks:** include if money moves.
* **C) Email/SMS/WhatsApp**
* **D) AI pipeline**
* **E) Calendar invites (`.ics`)**

**D2. Stack & Deployment** - what should this be built with? *(the backend is Go in every option; the database is D3)*
* **A) Go backend + React/Vite SPA `[Recommended default]`:** two deployables; Go serves JSON, Vite builds the SPA. Simplest path, and the backend build goes through the samber Golang skills.
* **B) Go backend + Next.js frontend:** Go stays the API; Next.js adds SSR, routing and server components. Choose it when SEO or server-rendered first paint matters.
* **C) Existing codebase (describe it):** must already be Go + React/Vite or Go + Next.js.

**Stack reality - decide this at design time, not at build time:**

- **Next.js frontend:** a Route Handler can stream SSE with `ReadableStream` and `text/event-stream`; set `runtime = 'nodejs'` for anything that needs Node APIs. Serverless hosts cap a function's lifetime (route segment `maxDuration`), so a feature that holds one connection for minutes needs a container host (Fly, Render, a VM) or a separate realtime service. Behind nginx, disable proxy buffering for streams. `cookies()` is async (`const jar = await cookies()`), and cookies are set in Route Handlers or Server Actions, not during render. The Go API stays the source of truth; Next.js does not re-implement business rules.
- **Go + Vite:** in production, serve both from one origin (reverse proxy, or the Go server serving the built SPA) so the HttpOnly session cookie stays first-party. In dev, proxy `/api` through Vite `server.proxy` with `changeOrigin: true` so cookies and SSE work without CORS. The SPA never reads the session cookie; it only calls the API.
- **Either frontend:** if the design needs WebSockets or long-lived SSE and the chosen host cannot hold them, that is a design constraint - name it in the blueprint instead of discovering it at deploy time.

**D3. Database** - what stores the data?
* **A) Postgres `[Recommended default]`:** relational, strong constraints, RLS, and JSONB when you need it.
* **B) MySQL:** relational and widely supported; access control is privilege-based, so tenant isolation lives in the repository layer (mandatory `tenant_id` filter).
* **C) MongoDB:** document model; flexible schema. Multi-document transactions require a replica set (not a standalone).
* **D) SQLite / embedded:** single-node or local-first.
* **E) Managed or other (describe it).**

---


### Decision Defaults (use when recommended or unsure)

| Signal from answers | Default decision |
|---|---|
| Multi-tenant, shared DB | `tenant_id` on every table, composite indexes, tenant-aware authz; one enforcement point, recorded: repository guard (samber doctrine) or RLS |
| Multi-tenant, isolated schema/DB | Schema/DB routing per tenant, no `tenant_id` column; migrations run per tenant |
| High contention | DB transaction + row lock or unique constraint, idempotency keys |
| Viral spikes | Stateless API, cache, queue, rate limits, backpressure |
| Real-time | SSE first; WebSocket only when the client also writes |
| Offline-first | Client queue, server idempotency, `updated_at` conflict resolution |
| Payments | Stripe as source of truth plus a local mirror, webhook idempotency, transactional outbox; add a ledger only if you hold balances or pay out |
| Low budget | Managed database of the chosen engine, single region, one deployable |
| Regulated data | PII separated, retention policy, audit log, delete/export flow |
| Authentication | HttpOnly cookie sessions (or a BFF); OAuth 2.0 Authorization Code + PKCE; short-lived tokens with refresh rotation; no tokens in `localStorage` |

Most defaults assume Postgres (`D3A`). On another engine (`D3B`-`D3E`, e.g. MySQL, SQLite, MongoDB, DynamoDB), enforce tenant isolation in the repository layer (mandatory `tenant_id` filter, composite keys) and use that database's equivalent for constraints and indexes.

### Worked extraction (a Zoom clone)

Use this as the pattern, not the answer; the same table shape works for any reference product.

| Element | Extraction |
|---|---|
| Objects | users, meetings (host, join code, lifecycle), attendance/participants, chat messages |
| Hard limits | room size (25 default), shareable code length, media never stored |
| Promise | host starts a room, guests join by link, audio/video/screen share, host controls |
| Tail to cut | webinars, dial-in numbers, breakout rooms, recordings, native apps |
| Difference list | 12-char base32 codes instead of 9-digit ids, no recording, web-only, waiting room on by default |
| Cannot copy | the SFU fleet and its global relay network; one regional SFU is a named risk and a scale trigger |
| Enforcement points | room capacity is enforced by the SFU at connect time (max_participants), never by an API counter; lobby expiry by the job |

Two things this table exposes immediately: the room code is a security surface, not a naming detail, and room capacity needs an owner that can enforce it atomically.

---

