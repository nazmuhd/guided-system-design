# guided-system-design

An agent skill that turns a rough product idea into an implementation-ready design, and stops there.

It interviews in plain language, then produces a blueprint with a data model, critical flows and crash windows, an API contract, a security and tenancy model, capacity math, scale triggers, a build order, acceptance tests, a red-team list and honest gate scores. It can also emit `DESIGN.md`, `schema.sql`, `openapi.yaml` and ADRs — and refuses to scaffold or write application code.

Stack scope: Go + Vite/React, or Next.js full-stack.

## Install

Copy the runtime files into your harness skills directory:

```bash
mkdir -p ~/.agents/skills/guided-system-design/references
cp SKILL.md ~/.agents/skills/guided-system-design/
cp references/*.md ~/.agents/skills/guided-system-design/references/
```

`SPEC.md`, `EVAL.md` and `evals/` are maintainer files; they are not needed at runtime.

## Layout

| Path | Role |
|---|---|
| `SKILL.md` | runtime router and behaviour contract |
| `references/interview.md` | clone extraction, question bank, decision defaults |
| `references/blueprint.md` | the 12 blueprint sections in detail |
| `references/guardrails.md` | security baseline, day-1 conventions, the three audits |
| `references/examples.md` | good vs bad data model and crash-safe write |
| `references/handoff.md` | handoff map, output contract, scope wording |
| `SPEC.md` | maintenance contract |
| `EVAL.md` + `evals/` | AXIS scenarios and config for maintainers |
| `scripts/quick_validate.py` | structural validator (vendored from skill-writer) |

## Validate

```bash
# structural check (skill-writer validator)
uv run scripts/quick_validate.py .

# the skill's own artifact rules, when a design produces files
psql -v ON_ERROR_STOP=1 -f schema.sql
psql -v ON_ERROR_STOP=1 -f schema_assertions.sql
npx @redocly/cli lint openapi.yaml
node scripts/check-parity.mjs
```

## Design notes

- `SKILL.md` stays under 20,000 characters; depth lives in `references/` and is loaded per phase.
- Third-party mechanisms (webhook signing, token TTLs, quotas) must be labelled `[Verified: source]` or `[Unverified: ...]`; the skill was hardened after a design assumed a webhook signing scheme from memory.
- The final gate separates `Correctness` (design-level enforcement points) from `Proven` (has anything run), so a design-only handoff can be honest about being design-only.
