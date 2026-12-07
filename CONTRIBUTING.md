# Contributing

Thanks for taking a look. This repo is a single agent skill with a strict contract; small, evidence-backed changes are welcome.

## Before you change anything

```bash
uv run scripts/quick_validate.py .   # must be valid, no warnings
```

The validator enforces the frontmatter, every referenced file, and the 20,000-character ceiling on `SKILL.md`. If a change is behaviour, run the relevant eval scenario as well.

## Ground rules

1. **Behaviour changes need an eval.** Add or update a scenario in `evals/scenarios/` with weighted, observable checks. A rule with no check is a wish.
2. **Regressions become scenarios.** If a real session exposed a bug, encode it before fixing it.
3. **`SKILL.md` is the router, not the encyclopedia.** Depth goes in `references/`; the router stays under 20k.
4. **No unverified vendor facts.** Webhook signing, token TTLs, quotas and limits must match `SPEC.md`'s verified-claims table, with a source.
5. **Do not widen the scope.** This skill designs; it never writes application code or scaffolds.
6. **Keep it honest.** If something is unproven, say so in the gate rather than claiming it.

## Workflow

```bash
git checkout -b fix/<short-name>
# edit
uv run scripts/quick_validate.py .
npx @netlify/axis run --config evals/axis.config.json --scenario <affected-scenario>
git commit -m "fix: <what changed>"
```

Commit style: `feat:`, `fix:`, `docs:`, `test:`, `chore:` — one intent per commit.

## Installing your change locally

```bash
cp SKILL.md ~/.agents/skills/guided-system-design/
cp references/*.md ~/.agents/skills/guided-system-design/references/
```

Skill fixes are not picked up until the installed copy is refreshed.

## Pull requests

Include:

- what changed and why (one paragraph)
- the validator output
- the eval score before and after, for behaviour changes
- anything you deliberately did not fix

## Reporting issues

Open an issue with the prompt you used, what you expected, and what the agent did. Transcripts help; secrets never belong in an issue.
