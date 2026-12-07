# Guided System Design Specification

Maintenance contract. Runtime instructions live in `SKILL.md` and `references/`; this file is not read during a design session.

## Intent

Turn a rough product idea into an implementation-ready design, then stop. The skill owns the interview, the constraints, the blueprint, the artifacts and their validation. It does not own the build.

## Scope

In scope:
- Mode selection (design, review, clone, rescue; quick/deep modifiers)
- Phase 0 restatement and assumptions
- Scoping interview with plain-language options
- Blueprint: architecture, data model, flows, API, security, reliability, capacity, triggers, build order, decision log, acceptance tests
- Optional artifacts: `DESIGN.md`, `schema.sql`, `openapi.yaml`, ADRs, and their validators
- Red-team list, self-check gaps, gate scores

Out of scope:
- Source code, scaffolding, dependency installs, Dockerfiles, CI, applied migrations
- Project builds, test runs, deployments
- Debugging, library usage, or implementing an agreed design (hand off instead)

## Users And Trigger Context

- Primary users: solo builders and small teams choosing an architecture, reviewing one, or cloning a product.
- Common requests: "design X", "review this design", "build me a X clone", "is this schema right", "what breaks at scale".
- Should not trigger for: "why does my effect run twice", "write the Go handler", "scaffold a Next.js app", "fix this bug".

## Runtime Contract

- Required first actions: state the mode in one line; write Phase 0 (one sentence, actors, 3-5 assumptions, correction check); offer the fast-track shortcut.
- Required outputs: blueprint or mode-specific findings, red-team list, self-check gaps, gate scores, one-line next step.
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

## Reference Architecture

- `SKILL.md` contains: the behavior contract, phase flow, pointers, rubric, quality bar, gate. Target under 20,000 characters.
- `references/` contains: interview bank and defaults, blueprint detail, guardrails and audit rules, worked examples, handoff and output contract.
- `evals/` contains: AXIS scenarios and config. Not routed from `SKILL.md`.
- `scripts/` and `assets/`: none. Validation commands are run ad hoc against a scratch environment.

## Validation

- Lightweight: `uv run scripts/quick_validate.py .` from the skill-writer directory, or any structural check that enforces valid frontmatter, existing referenced files and the 20k ceiling.
- Deeper: run one scenario end to end; when artifacts are produced, apply `schema.sql`, lint `openapi.yaml` and run the parity check, including its negative test.
- Holdouts: clone mode and the vendor-fact case, since both regressed in practice.
- Acceptance gates: no structural errors, no size warning, no critical eval dimension regressed, and the motivating case improved.

## Known Limitations

- Design-only: runtime behavior is never exercised, so the gate can only reach "ready to build (design-only)".
- Clone extraction still needs judgment about what defines the reference product.
- References cost one tool read each; harnesses that cannot read bundled files degrade the design to the inline summaries.
- Cost figures are estimates until checked against real bills.

## Maintenance Notes

- Update `SKILL.md` when behavior changes: questions, phases, gate, scope.
- Update `references/` when detail changes; keep every path referenced from `SKILL.md`.
- Update `SPEC.md` when scope, gate semantics, reference architecture or the evidence model changes.
- Add an eval scenario for every regression found in a real session.
- Run structural validation and record the character count after every edit.
