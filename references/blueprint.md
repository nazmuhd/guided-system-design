# Blueprint reference

Open when: writing Phase 3. Each section keeps to a few bullets in default mode; expand fully only in deep mode.

## Phase 3: System Design Blueprint

Once the interview is answered (or the user chooses defaults), generate a structured design document with these sections. Keep each section to a few bullets in the default mode so the whole document stays readable in one sitting; expand fully only in deep mode.

In review and rescue modes, do not generate the full blueprint: produce the output the Output Contract specifies for that mode, and include only the sections you actually change.

0. **One-Pager & Assumptions**
   * What it is, who it is for, the core loop, constraints, and every `[Assumed]` or `[Unknown]` item.
1. **Architecture Overview & Diagram**
   * High-level components (Client, Edge/CDN, API, Primary DB, Cache/Queue, Worker, External Services), data flow, and a **Mermaid** diagram (ASCII fallback).
   * Where the client runs, what holds its long-lived connections (SSE or WebSocket), where auth state lives, and which host can actually hold that connection (see Stack reality under D2).
   * Client architecture for the React/Vite or Next.js frontend: routes and screens, state ownership (server vs client), data fetching, auth transport, error and loading states, and a performance budget.
2. **Core Data Model & Lifecycle**
   * Key tables or collections, keys and references (relational or document model), critical indexes and constraints (e.g., unique composite indexes to prevent duplicates), entity lifecycles (states, legal transitions, who triggers each), money lifecycle (entitlement per subscription status, the zero-price and trial paths, and - when refunds are out of v1 - the `charge.refunded` consequence for full vs partial refunds, who records the credit note, and what the reconciler does), plus retention, deletion, export, and backup/RPO/RTO. When D1 is A, write one line - "no money flow in v1" - and skip the money lifecycle instead of inventing one.
3. **Critical Flows & Concurrency Handling**
   * Step-by-step sequence for the hardest 2-3 flows (login/session refresh, checkout with inventory lock, webhook idempotency, background fan-out, offline sync conflict resolution) and the exact concurrency mechanism used. For every external event, state timeout, duplicate, out-of-order and late-arrival behavior. When the event comes from a third-party product, take its signing scheme, retry policy and limits from the docs and label them `[Verified]` or `[Unverified]`. For every capacity or concurrency limit, name the exact mechanism that enforces it, not a component category - "the SFU rejects the 26th connection at max_participants", "the exclusion constraint rejects overlapping rows", "the queue visibility timeout expires the hold" - and the rule for late arrivals: what happens when the limit is hit, or a hold is confirmed after it expired.
4. **API Design & Conventions**
   * Core REST/RPC endpoints with methods, payloads, authn/authz rules, pagination, idempotency, error shape, and rate-limiting strategy. Cover every endpoint the design mentions (auth, admin, webhooks), and define 401/403/409 plus an error-code taxonomy.
   * API client: types generated from `openapi.yaml`, error-envelope handling, and the retry and idempotency rules the frontend must honour.
5. **Security, Tenancy & Privacy**
   * Isolation model, authorization model with a roles x resources permission matrix (who can read or write which fields), data classification, data residency, secrets, encryption, audit, and compliance obligations.
6. **Reliability, Observability & SLOs**
   * Failure modes, retries/backoff, dead-letter handling, degradation strategy, logs/metrics/traces, alerts, and the SLO you are targeting, including a latency budget (p95 target) alongside availability. Name each background job with its schedule, locking, retry/DLQ, and what it reconciles.
7. **Capacity & Cost**
   * Napkin math (DAU -> peak QPS -> storage/year -> read/write ratio) and a rough monthly cost range.
8. **Scale Triggers & Evolution**
   * What is intentionally simple for v1, and the concrete metric that triggers each next step (e.g., "when p95 > 300ms, add a cache").
9. **Build Order (MVP Milestones)**
   * A phased 3-step roadmap starting with a walking skeleton, with a rough effort estimate per milestone, so the user can start coding immediately.
10. **Decision Log, Open Questions & Anti-Scope**
    * Decisions with rejected alternatives, unresolved questions (and how to resolve them), what would change this design, and what v1 explicitly will not do.
11. **Acceptance Tests**
    * For every invariant, state transition and money rule, name the check that proves it: a SQL assertion, an HTTP test, or a load test, and where it runs.
    * A rule with no check that fails when it is broken is a wish, not a design. Mark which checks are automated on day 1 and which are manual.

---

