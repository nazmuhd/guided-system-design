# Guided System Design Specification

Maintenance contract. Runtime instructions live in `SKILL.md` and `references/`; this file is not read during a design session.

## Intent

Turn a rough product idea into an implementation-ready design, then stop. The skill owns the interview, the constraints, the blueprint, the artifacts and their validation. It does not own the build.

This is stage 1 of a two-stage pipeline. It designs both sides of a Go + React/Vite or Go + Next.js product, then hands off: the samber Golang skills implement the backend, the React/Next.js frontend skills implement the client, and neither re-interviews the user about architecture.

## Scope

In scope:
- Mode selection (design, review, clone, rescue; quick/deep modifiers)
- Phase 0 restatement and assumptions
- Scoping interview with plain-language options
- Blueprint: architecture, data model, flows, API, security, reliability, capacity, triggers, build order, decision log, acceptance tests
- Handoff artifacts, default when the design will be built: `DESIGN.md`, `schema.sql`, `openapi.yaml`, `BUILD.md`, ADRs, and their validators
- Frontend contract: routes and screens, state ownership, data fetching, auth transport, error states, performance budget
- Red-team list, self-check gaps, gate scores

Out of scope:
- Source code, scaffolding, dependency installs, Dockerfiles, CI, applied migrations
- Project builds, test runs, deployments
- Debugging, library usage, or implementing an agreed design (hand off instead)

## Users And Trigger Context

- Primary users: solo builders and small teams choosing an architecture, reviewing one, or cloning a product.
- Common requests: "design X", "design X and then build it", "design the full-stack app", "review this design", "build me a X clone", "is this schema right", "what breaks at scale".
- Should not trigger for: "why does my effect run twice", "write the Go handler", "scaffold a Next.js app", "fix this bug".

## Runtime Contract

- Required first actions: state the mode in one line; claim the design step even when the request also asks to build, and state the two-stage boundary; write Phase 0 (one sentence, actors, 3-5 assumptions, correction check); offer the fast-track shortcut.
- Required outputs: blueprint or mode-specific findings (backend and frontend contract), red-team list, self-check gaps, gate scores, one-line next step, and the handoff bundle (`DESIGN.md`, `schema.sql`, `openapi.yaml`, `BUILD.md`, ADRs) when the design will be built.
- Non-negotiable constraints: server-side authorization per request; one named isolation enforcement point; idempotency on writes and webhooks; transactional outbox; PII lifecycle; backups with RPO/RTO; third-party facts labelled `[Verified: source]` or `[Unverified: ...]`.
- Bundled files loaded at runtime: `references/interview.md`, `references/blueprint.md`, `references/guardrails.md`, `references/examples.md`, `references/handoff.md`, per the Reference map in `SKILL.md`.

## Source And Evidence Model

Authoritative sources:
- This skill's own rules (gate, audits, quality bar)
- `schema.sql` applied on a scratch Postgres; `openapi.yaml` linted; cross-artifact parity script
- Context7 and vendor docs for any third-party mechanism

Useful improvement sources:
- Positive examples: a validated design session whose artifacts applied, linted and matched
- Negative examples: the zoom-clone session that produced five corrections (webhook signing assumed, `citext` case behavior, code-group length, retention rule count, API-only validation)
- Validation results: psql output, redocly output, parity counts, negative tests
- Review feedback on the gate being unreachable for design-only work

Must not store: secrets, tokens, customer data, private URLs or identifiers that are not needed to reproduce a case.

### Verified vendor claims

`SKILL.md` and `references/` make a small number of factual claims about third-party products. Each one is listed here with the source it was checked against on 2026-12-07. A vendor claim that is not in this table is not verified: do not add one without adding a row.

| Claim | Source |
|---|---|
| Route Handlers can stream SSE with `ReadableStream` and `text/event-stream` | Next.js docs, `docs/01-app/02-guides/streaming.mdx` (Context7) |
| `runtime = 'nodejs'` is a route segment config; `maxDuration` sets the execution limit platforms read from the build | Next.js docs, `.../route-segment-config/maxDuration.mdx` (Context7) |
| `cookies()` is async; mutation is rejected outside a Server Action or Route Handler with `Cookies can only be modified in a Server Action or Route Handler` | Next.js source, `request-cookies.ts` (Context7) |
| Self-hosting streams behind nginx needs proxy buffering disabled (`X-Accel-Buffering: no`) | Next.js docs, `docs/01-app/02-guides/self-hosting.mdx` (Context7) |
| Vite dev server proxies with `server.proxy` and `changeOrigin` | Vite docs, `docs/config/server-options.md` (Context7) |
| PostgreSQL row-level security uses `ALTER TABLE ... ENABLE ROW LEVEL SECURITY` and `CREATE POLICY` | `postgresql.org/docs/current/ddl-rowsecurity.html` (Context7) |
| MongoDB multi-document transactions require a replica set or sharded cluster; standalone deployments do not support them | MongoDB manual, `core/transactions-production-consideration.txt` (Context7) |
| Stripe refunds are line-item credits: a credit note can generate a refund (`refund_amount`) or link an existing one; partial refunds are an amount, not a status change | `docs.stripe.com/tax/invoicing/refunds` (Context7) |
| Stripe subscriptions have `incomplete`, `incomplete_expired`, `trialing`, `active`, `past_due`, `canceled`, `unpaid`, `paused`; `incomplete_expired` is terminal | `docs.stripe.com/api/subscriptions/object` (Context7) |
| A free trial without a payment method can be made to `pause` at trial end (`trial_settings[end_behavior][missing_payment_method]`) | `docs.stripe.com/billing/subscriptions/trials/free-trials` (Context7) |
| MySQL access control is privilege and role based | `dev.mysql.com/doc/mysql-secure-deployment-guide/8.0/en/secure-deployment-roles-dynamic-privileges.html` (Context7) |
| Stripe signs webhooks with `Stripe-Signature`; the timestamp is inside the signed payload, libraries default to a 5-minute tolerance, and retries are re-signed | `docs.stripe.com/webhooks` (Context7) |
| Stripe does not guarantee event order; dedupe by event id, not `created` | `docs.stripe.com/webhooks` (Context7) |
| Stripe idempotency keys are retained at least 24 hours; reuse after removal can execute a new request | `docs.stripe.com/error-low-level` (Context7) |

Re-check this table when a stack major version changes, and delete any claim that no longer holds.

## Reference Architecture

- `SKILL.md` contains: the behavior contract, phase flow, pointers, rubric, quality bar, gate. Target under 20,000 characters.
- `references/` contains: interview bank and defaults, blueprint detail, guardrails and audit rules, worked examples, handoff and output contract.
- `evals/` contains: AXIS scenarios and config. Not routed from `SKILL.md`.
- `scripts/` contains: the vendored structural validator `quick_validate.py` (same checks the skill-writer validator runs: frontmatter, referenced files, size ceiling).
- `assets/` contains: `AGENTS.md`, the routing snippet for a project root. Validation commands are run ad hoc against a scratch environment.

## Validation

- Lightweight: `uv run scripts/quick_validate.py .` from this repository, which enforces valid frontmatter, existing referenced files and the 20k ceiling.
- Deeper: `npx @netlify/axis run --config evals/axis.config.json` (agent: opencode). Each scenario copies the skill into `.agents/skills/guided-system-design` because AXIS does not inject skills for the opencode adapter; `skill-loads` proves the wiring before any design run. When artifacts are produced, apply `schema.sql`, lint `openapi.yaml` and run the parity check, including its negative test.
- Holdouts: clone mode and the vendor-fact case, since both regressed in practice.
- Acceptance gates: no structural errors, no size warning, no critical eval dimension regressed, and the motivating case improved.

## Known Limitations

- Design-only: runtime behavior is never exercised, so the gate can only reach "ready to build (design-only)".
- Clone extraction still needs judgment about what defines the reference product.
- References cost one tool read each; harnesses that cannot read bundled files degrade the design to the inline summaries.
- Cost figures are estimates until checked against real bills.
- Frontend implementation is out of scope by design: the design fixes routes, state, data fetching and the auth transport, then the React/Next.js skills write the code.
- Skill selection belongs to the harness. A request that also says "scaffold" can pull implementation skills first; the description claims priority and a routing line in `AGENTS.md` is the reliable fix. Nothing in the skill can force its own selection.

## Maintenance Notes

- Update `SKILL.md` when behavior changes: questions, phases, gate, scope.
- Update `references/` when detail changes; keep every path referenced from `SKILL.md`.
- Update `SPEC.md` when scope, gate semantics, reference architecture or the evidence model changes.
- Add an eval scenario for every regression found in a real session.
- Run structural validation and record the character count after every edit.
