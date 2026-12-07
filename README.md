# guided-system-design

Stage 1 of a two-stage build: turn a rough product idea into a polished, implementation-ready system design, then stop.

It interviews in plain language, sharpens the idea, then produces a blueprint covering the Go backend (data model, flows, API, security, jobs, capacity) and the React/Vite or Next.js frontend contract (routes, state, data fetching, auth transport). It emits a handoff bundle — `DESIGN.md`, `schema.sql`, `openapi.yaml`, `BUILD.md`, ADRs — that both build stages consume. It refuses to scaffold or write application code.

Stack scope: Go backend with a React+Vite or Next.js frontend.

## Pipeline

1. **This skill:** idea → polished design + handoff bundle (Go backend and React/Vite or Next.js frontend contract).
2. **Backend build:** the samber Golang skills, from `BUILD.md` and `schema.sql`.
3. **Frontend build:** `vercel-react-best-practices`, `shadcn` and the project's React/Next.js tooling, from `openapi.yaml` and `DESIGN.md`.

Neither build stage re-interviews the user about architecture.

Skill selection belongs to the harness, so add one routing line to the project's `AGENTS.md` for reliability:

```
For a new product, feature or backend: run guided-system-design first, then the stack skills.
```

The skill's description claims priority for design requests that also say "build", but only `AGENTS.md` can enforce the order. A ready-to-copy file lives at `assets/AGENTS.md`.

## Install

Copy the runtime files into your harness skills directory:

```bash
mkdir -p ~/.agents/skills/guided-system-design/references
cp SKILL.md ~/.agents/skills/guided-system-design/
cp references/*.md ~/.agents/skills/guided-system-design/references/
```

`SPEC.md`, `EVAL.md`, `evals/` and `scripts/` are maintainer files; they are not needed at runtime.

## Layout

| Path | Role |
|---|---|
| `SKILL.md` | runtime router and behaviour contract |
| `references/interview.md` | clone extraction, question bank, decision defaults |
| `references/blueprint.md` | the 12 blueprint sections in detail |
| `references/guardrails.md` | security baseline, day-1 conventions, the three audits |
| `references/examples.md` | good vs bad data model and crash-safe write |
| `references/handoff.md` | handoff map, `BUILD.md` contract, output contract |
| `SPEC.md` | maintenance contract |
| `assets/AGENTS.md` | routing snippet: design first, then the build skills |
| `EVAL.md` + `evals/` | AXIS scenarios (opencode) and config |
| `scripts/quick_validate.py` | structural validator (vendored from skill-writer) |

## Validate

```bash
# structural check
uv run scripts/quick_validate.py .

# runtime evals (opencode; no API keys needed)
npx @netlify/axis run --config evals/axis.config.json
```

When a design produces artifacts, validate them before handing off:

```bash
psql -v ON_ERROR_STOP=1 -f schema.sql
psql -v ON_ERROR_STOP=1 -f schema_assertions.sql
npx @redocly/cli lint openapi.yaml
node scripts/check-parity.mjs
```

## Design notes

- `SKILL.md` stays under 20,000 characters; depth lives in `references/` and is loaded per phase.
- Third-party mechanisms (webhook signing, token TTLs, quotas, named headers) must be labelled `[Verified: source]` or `[Unverified: ...]`. The skill was hardened after a design assumed a webhook signing scheme from memory.
- The final gate separates `Correctness` (design-level enforcement points) from `Proven` (has anything run), so a design-only handoff can be honest about being design-only.
- The bundle is the contract with stage 2: if `BUILD.md` would leave a decision open, it must be closed in the design first.
