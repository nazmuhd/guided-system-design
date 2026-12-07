# Guardrails reference

Open when: writing the blueprint (baseline) and before delivering (audits).

## Non-Negotiable Baseline

### Security (always include, never a menu choice)

- Authentication plus **server-side authorization** on every request; deny by default.
- Parameterized queries and input validation at the boundary.
- Secrets in a manager, never in code; TLS everywhere.
- Least-privilege database roles and API keys.
- Rate limits and abuse protection on public endpoints.
- Audit log for sensitive actions.
- Encrypted backups and a tested restore.
- Dependency and secret scanning in CI.
- Tenant or role isolation enforced in the data layer, with one named enforcement point per shared database (repository guard, or RLS as an explicit recorded decision), not only in the API.
- PII minimized, separated from operational data, with a delete/export path.

### Day-1 Conventions (always specify)

- ID strategy (ULID/UUIDv7 vs. serial), with tenant-scoped keys when multi-tenant.
- Timestamps in UTC; `timestamptz` in Postgres.
- Money as integer minor units, never floats; an append-only ledger only if you hold balances or pay out.
- Idempotency keys on writes and webhooks.
- Transactional outbox for events; never dual-write database and queue.
- Standard error envelope, cursor pagination, request IDs, API versioning.
- Expand/contract migrations, feature flags, rollback plan.
- Split stack (API + SPA): two deployables; prefer same-origin via a reverse proxy so cookie auth works, otherwise plan an explicit CORS allowlist. Keep the API base URL in frontend env config.
- Auth: prefer server-side sessions in HttpOnly cookies (or a BFF); OAuth uses Authorization Code + PKCE; never store tokens in `localStorage`. Decide session vs JWT at design time, not the hashing or token-validation details.
- Implementation details: name only what the design needs (session vs token, transaction boundary, index, idempotency store). At the end of the design, hand the build to the samber skills in **Scope Boundary: Design, Not Code**. Authentication and authorization stay with this skill, because no samber skill covers them.

---


## Output Quality Bar

A design is only good if a competent engineer could start building from it without asking follow-up questions. Apply these rules to every section:

1. **Be specific, never generic.** "Add a cache" is worthless; "cache meetup detail for 60s, invalidate on organizer edit" is a decision.
2. **Every number has a derivation.** Do not state "5 QPS" without the DAU -> actions/day -> peak multiplier that produced it.
3. **Every mechanism names its storage or enforcement.** Idempotency -> table. Dedupe -> unique key. Rate limit -> store and window. Counter -> invariant + reconciliation job.
4. **Every external call names its failure mode.** Timeout, retry policy, duplicate handling, and what the user sees when it fails.
5. **Every state has an owner and a trigger.** Who moves it, what event, and what happens if the event never arrives.
6. **No `TBD` without an owner and a date.** "Undecided" is acceptable; "TBD" alone is not.
7. **Distinguish decided, assumed, unknown.** Never present an assumption as a decision.
8. **One source of truth per concept.** If two sections restate a rule, they must agree; link instead of repeating.
9. **Cut anything that does not change what gets built.** Length is not quality; a design that is 40% shorter with the same decisions is better.
10. **Say what you would cut.** A good architect names the smallest viable version, not the most complete one.
11. **Name the crash window between every pair of writes.** For each multi-step write, state what is left behind if the process dies at that point, and make the retry resume instead of re-running. The failure-window audit in `references/guardrails.md` has the rules.
12. **Never state a third-party mechanism from memory.** Cite the doc and label it `[Verified]` or `[Unverified]` - webhook signing, token TTLs, quotas, and any header or scope named in passing. A hypothesis in a schema becomes a bug in every artifact derived from it.

## The three audits

Each one has caught defects that prose review missed.

**Failure-window audit.** For every write path touching more than one row or service, walk the steps and ask "if the process dies after this step, what is left behind?".

- Two writes that must agree belong in one transaction.
- A dedupe or claim row is written before the work and acknowledged only after it (`processed_at`); never insert-then-`200`.
- A replay resumes the unfinished step; it does not re-run from the top and collide with its own unique index.
- An external call after commit leaves an "in progress" marker so the retry knows to continue.
- The idempotency record is written in the same transaction as the effect it protects.

**Reachability audit.** Every value the schema allows must be producible and consumable.

- Every enum or status value has a producer (endpoint or job) and a consumer. An unreachable value is dead state: delete it or add the producer.
- Every transition is guarded (for example `WHERE status = $current`), and any transition not listed is rejected.
- Every endpoint states its auth level; every error code is produced by at least one path.
- Every state has an exit; no terminal state traps a resource.

**Contract parity audit.** The design, schema and contract are one model written three times.

- Every API field maps to a column, or is computed and labelled as such.
- Required-ness matches nullability; validation rules match (length, pattern, enum, range).
- Every endpoint appears in the design table and in `openapi.yaml`; every table appears in the design and in `schema.sql`; the counts match.
- Deletion semantics match retention: if records must survive, no cascade deletes them.


## Third-party event traps (verified 2026-12-07)

- **Stripe signatures:** `Stripe-Signature` carries a timestamp that is part of the signed payload; the official libraries default to a 5-minute tolerance, and every retry is re-signed. Never cache a signature, and never set the tolerance to 0 (that disables the recency check).
- **Stripe ordering:** delivery order is not guaranteed. Dedupe on the event id, never on `created` (second resolution, so collisions are normal).
- **Stripe idempotency keys:** retained for at least 24 hours. Retrying with the same key after it is dropped can execute a second request, so bound retries to that window and then reconcile from the object or the webhook.
- **Google Calendar:** push channels expire and are not auto-renewed; an invalid sync token returns `410 fullSyncRequired` and requires a full re-sync.

Sources: docs.stripe.com/webhooks, docs.stripe.com/error-low-level, developers.google.com/workspace/calendar.
