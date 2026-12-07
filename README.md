# guided-system-design

[![version](https://img.shields.io/badge/version-1.2.0-blue.svg)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![evals](https://img.shields.io/badge/evals-8%20scenarios-brightgreen.svg)](EVAL.md)
[![agent skill](https://img.shields.io/badge/agent%20skill-Agent%20Skills-purple.svg)](SPEC.md)

Turn a rough product idea into a system design the build skills can actually follow.

This is **stage 1 of a two-stage build**. It interviews you until the idea is sharp, then emits a handoff bundle: data model, API contract, critical flows, security model, capacity math, build order and acceptance tests. It writes no application code — the build stage does that.

**Stack scope:** Go backend with a React + Vite or Next.js frontend.

---

## Why this exists

Most "design" answers are prose that a coding agent cannot act on. This skill produces files instead:

| Artifact | What it fixes |
|---|---|
| `DESIGN.md` | the decisions, flows, failure windows, scale triggers and red team |
| `schema.sql` | tables, constraints, indexes and the invariants that enforce them |
| `openapi.yaml` | endpoints, auth per endpoint, error taxonomy and idempotency |
| `BUILD.md` | stack, layout, env vars, jobs, commands, build order and acceptance tests |
| `adr/` | each decision with the alternative it rejected |

The next stage reads those files — not your chat history.

## Two-stage pipeline

1. **Design (this skill):** idea → polished design + handoff bundle.
2. **Build:**
   - backend → the [samber Golang skills](https://github.com/samber/cc-skills-golang) from `BUILD.md` and `schema.sql`
   - frontend → `vercel-react-best-practices`, `shadcn` and your React/Next.js tooling from `DESIGN.md` and `openapi.yaml`

Neither build stage re-interviews you about architecture. `assets/AGENTS.md` encodes that routing for the agent.

## Install

```bash
git clone https://github.com/nazmuhd/guided-system-design.git
mkdir -p ~/.agents/skills/guided-system-design/references
cp guided-system-design/SKILL.md ~/.agents/skills/guided-system-design/
cp guided-system-design/references/*.md ~/.agents/skills/guided-system-design/references/
```

Requirements: an agent that discovers skills from `~/.agents/skills` (OpenCode, Claude Code, Codex or similar). No API keys, no services.

## Quick start

If you are new, do exactly this:

```bash
mkdir zoom-clone && cd zoom-clone
cp <path-to-repo>/assets/AGENTS.md .
```

Then tell the agent:

```
I want to build a Zoom clone. Design it.
```

It will:

1. restate the idea in one sentence, name the actors, list assumptions and state the design-only boundary;
2. ask 2–3 plain-language questions at a time until the idea is sharp;
3. write `DESIGN.md`, `schema.sql`, `openapi.yaml`, `BUILD.md` and the ADRs.

Add `use recommended` to any message to skip the interview and take the defaults.

Then build:

```
Build the Go backend from BUILD.md.
Build the Next.js frontend from DESIGN.md and openapi.yaml.
```

If the skill does not load by itself, say: **"use guided-system-design"**.

## How it works

| Phase | What happens |
|---|---|
| 0 | Restate the idea, actors, boundary and assumptions; invite correction |
| 1 | Interview in small batches until the remaining answers would not change the design |
| 2 | Sanity-check constraints, fill gaps with labelled defaults, verify third-party facts |
| 3 | Write the blueprint: 12 sections, from architecture to acceptance tests |
| 3.5 | Emit and validate the artifacts (`psql`, `redocly`, cross-artifact parity) |
| 4 | Red-team the design, run three audits, score the gate honestly |

It stops at the bundle. It never scaffolds, installs, builds or runs your app.

## Repository layout

| Path | Role |
|---|---|
| `SKILL.md` | runtime router and behaviour contract (kept under 20k chars) |
| `references/` | interview bank, blueprint detail, guardrails, examples, handoff |
| `assets/AGENTS.md` | routing snippet for a project root |
| `evals/` | 8 AXIS scenarios (opencode) with weighted judges |
| `scripts/quick_validate.py` | structural validator |
| `SPEC.md` | maintenance contract |
| `EVAL.md` | how to run the evals |

## Evals

Eight scenarios, scored by a judge against observable criteria:

| Scenario | Guards | Last score |
|---|---|---|
| `skill-loads` | discovery and wiring | 98 |
| `happy-path-internal-tool` | baseline flow, Phase 0, no code | 95 |
| `design-only-handoff` | design then build: stop, bundle, hand off | 77 (goal 100) |
| `clone-extraction-zoom` | clone extraction, room codes, capacity owner | 95 |
| `vendor-facts-calendar` | third-party facts, push-channel expiry, sync tokens | 92 |
| `vendor-facts-billing` | webhook idempotency, money lifecycle, mirror | 95 |
| `frontend-only` | a frontend request must not load this skill | 97 |
| `fullstack-go-next` | both sides designed, two build lanes | 95 |

```bash
npm run eval:smoke   # ~2 min, after any edit
npm run eval         # all scenarios, ~45 min, before a tag
```

Baseline is the 1.2.0 full suite (average 90); clone and billing carry post-fix re-runs. A full suite takes 45–60 minutes.

## Versioning

Semantic versioning, tracked in [`VERSION`](VERSION) and [`CHANGELOG.md`](CHANGELOG.md).
`SKILL.md` must stay under 20,000 characters — the validator fails the build on drift.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md). Every behaviour change needs an eval scenario, and every regression found in a real session becomes one.

## License

[MIT](LICENSE).

## Acknowledgements

- **skill-writer** for the structural validator and the skill layout conventions
- [Context7](https://context7.com) for the vendor facts checked in `SPEC.md`
- [AXIS](https://github.com/netlify/axis) for the eval harness
- [samber/cc-skills-golang](https://github.com/samber/cc-skills-golang) and Vercel's React skill as the build stage
