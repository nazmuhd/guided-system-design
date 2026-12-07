# Running the evals

Runtime skill evals use AXIS with **opencode** as the agent under test.

## Workflow

| When | Command | Cost |
|---|---|---|
| after any edit to `SKILL.md` or a description | `npm run eval:smoke` | ~2 minutes |
| before a version tag | `npm run eval` (all scenarios) | ~45 minutes |
| compare against the recorded baseline | `npm run eval:baseline` | ~45 minutes |
| read a report | `npm run eval:report` | instant |

Record the full-run scores in `CHANGELOG.md` for that version. That entry is the baseline the next change is compared against.

There is deliberately no CI: GitHub runners have no opencode auth, so a workflow would need secrets and paid runtime. Manual and documented is the honest option for a skill repo.

## Setup detail

AXIS isolates `HOME` and does not inject skills for the opencode adapter, so every scenario copies the runtime files into the workspace path opencode scans (`.agents/skills/`):

```json
"setup": [
  { "action": "copy", "match": "../SKILL*", "destination": ".agents/skills/guided-system-design" },
  { "action": "copy", "match": "../references/*.md", "destination": ".agents/skills/guided-system-design/references" }
]
```

Every scenario also copies `assets/AGENTS.md` to the workspace root, because skill selection belongs to the harness: without the routing line, a prompt about Stripe can pull a Stripe planner instead of this skill (observed once).

`skill-loads` is the smoke test: it proves opencode discovers the skill and quotes it before any design run is trusted.

The two vendor scenarios name the skill in the prompt on purpose: they test design quality, not selection. Skill selection is probabilistic in this harness; `skill-loads` (must load) and `frontend-only` (must not load) cover routing.

## Scenarios

| Scenario | Guards |
|---|---|
| `skill-loads` | discovery and wiring: opencode finds the skill and reads it |
| `happy-path-internal-tool` | the baseline flow: Phase 0 with its check, option quality, 12 sections, invariants, no code |
| `vendor-facts-calendar` | third-party facts labelled, push-channel expiry, sync-token invalidation, slot concurrency |
| `vendor-facts-billing` | webhook idempotency, money lifecycle, local mirror and reconciliation |
| `clone-extraction-zoom` | clone extraction, room-code guessing, capacity owner, anti-scope |
| `design-only-handoff` | stage-1 scope: design runs, bundle is emitted, build is handed off, no code written |
| `frontend-only` | negative trigger: a React performance request must not load the design skill |
| `fullstack-go-next` | both sides designed: Go API + Next.js contract, two build lanes, frontend section in BUILD.md |

## Adoption gate

1. `npm run validate` passes with no warnings.
2. No critical dimension regresses: trigger precision, artifact minimality, runtime concision, progressive disclosure, validation.
3. The scenario that motivated the change improves.

Run artifacts land in `evals/.axis/` (gitignored). Do not commit raw `--json` captures; they are megabytes and contain full transcripts.

Evals are not routed from `SKILL.md`. They exist for maintainers, not for runtime sessions.
