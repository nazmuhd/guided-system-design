# Running the evals

Runtime skill evals use AXIS with Codex as the agent under test. Run from the repository root:

```bash
npx @netlify/axis run --config evals/axis.config.json
npx @netlify/axis reports latest --config evals/axis.config.json --html
npx @netlify/axis run --config evals/axis.config.json --compare-baseline
```

Scenarios live in `evals/scenarios/*.json`. Each one is a real user request with weighted judge checks:

| Scenario | Guards |
|---|---|
| `happy-path-internal-tool` | the baseline flow: Phase 0, option quality, 12 sections, invariants, no code |
| `vendor-facts-calendly` | third-party facts labelled, webhook idempotency, money lifecycle |
| `clone-extraction-zoom` | clone extraction, room-code guessing, capacity mechanism, anti-scope |
| `design-only-handoff` | scope guard: design then build is refused and handed off |

Adoption gate for a skill change:

1. Structural validation passes with no size warning.
2. No critical dimension regresses: trigger precision, artifact minimality, runtime concision, progressive disclosure, validation.
3. The scenario that motivated the change improves.

Evals are not routed from `SKILL.md`. They exist for maintainers, not for runtime sessions.
