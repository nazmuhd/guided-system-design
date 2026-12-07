# Changelog

All notable changes to this skill are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses
[semantic versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.4] - 2026-12-07

### Verified

- Billing with the skill pinned: 95 axis / 97 goal, 25 minutes.
  Money lifecycle 5/10 -> 10/10, third-party labels 10/10, mirror 10/10,
  webhook dedupe 9/10.
- Vendor scenarios now name the skill in the prompt, so they test design quality
  rather than probabilistic skill selection. Routing stays covered by
  `skill-loads` and `frontend-only`.

## [1.3.3] - 2026-12-07

### Fixed

- The money lifecycle now requires the refund *consequence*, not the self-serve
  feature: when refunds are out of v1, the design must still say what
  `charge.refunded` does for full vs partial refunds, who records the credit
  note, and what the reconciler repairs. The billing design scoped refunds out
  entirely and scored 5/10.
- Entitlement is required per subscription status (`trialing`, `active`,
  `past_due`, `unpaid`, `paused`, `canceled`, `incomplete`).

### Verified (Context7)

- Stripe refunds are line-item credits; a credit note generates or links a refund,
  and a partial refund is an amount, not a status change.
- `incomplete_expired` is terminal; a trial with no payment method can be set to
  `pause` at trial end.

## [1.3.2] - 2026-12-07

### Fixed

- The capacity enforcement point is now part of the clone extraction's hard-limits
  row, so it is produced even when the model skips the enforcement-points row:
  "enforced by the SFU at connect time, never by an API counter".
- Phase 3 and the rubric now ask for the mechanism that enforces each limit, not a
  component name.
- The money lifecycle asks for the zero-price, refund and partial-refund path per
  money state, and the event that moves it. Billing scored 5/10 on this twice.

### Verified

- Billing: 90 axis / 85 goal, third-party labels 0/10 -> 10/10.
- Clone: 95 axis / 100 goal, capacity enforcement 2/10 -> 10/10 (SFU
  `max_participants` plus the late-arrival rule), 26 minutes.
- These two re-runs are the post-fix evidence; the other six scenarios are the
  1.2.0 baseline.

## [1.3.1] - 2026-12-07

### Fixed

- A chat-only design is now an explicit failed run: the top stop rule says the
  four bundle files must exist on disk, in every mode including quick.
- The routing snippet is imperative: guided-system-design MUST run before Stripe,
  Supabase, Vercel or Go skills for a design request. The verification run showed
  skill selection is probabilistic; the routing line is the lever that works.

### Known

- A verification run of clone and billing regressed for harness reasons, not rule
  reasons: clone answered in chat without writing files, billing loaded a Stripe
  planner. Both are addressed above and need one re-run to confirm.

## [1.3.0] - 2026-12-07

### Fixed

- Capacity limits now require the exact enforcement mechanism, not a component
  category ("the SFU rejects the 26th connection at max_participants"), and the
  clone example names it. The baseline clone run scored 2/10 on this check.
- Third-party labels must appear in `DESIGN.md`, not only in chat. The baseline
  billing run wrote three `[Verified]` labels in the conversation but none in the
  file, so the judge scored it 0/10.

### Eval baseline

First full suite on 1.2.0 (8 scenarios, 59 minutes, tournament average 90):

| Scenario | Axis | Goal |
|---|---|---|
| skill-loads | 98 | 98 |
| happy-path-internal-tool | 95 | 95 |
| design-only-handoff | 77 | 100 |
| frontend-only | 97 | 100 |
| fullstack-go-next | 95 | 100 |
| vendor-facts-calendar | 92 | 93 |
| vendor-facts-billing | 86 | 77 |
| clone-extraction-zoom | 76 | 75 |

The two goal scores below 80 are the defects fixed above.

## [1.2.0] - 2026-12-07

### Added

- Full-stack design: the blueprint now covers the React/Vite or Next.js frontend
  contract (routes, state ownership, data fetching, auth transport, error states,
  performance budget) alongside the Go backend.
- `BUILD.md` handoff contract, including the frontend section and the
  backend-then-frontend build order.
- `assets/AGENTS.md` routing snippet for a project root.
- Eval scenarios for frontend exclusion and full-stack design (8 in total).

### Changed

- Stack scope is now a Go backend with a React + Vite or Next.js frontend.
  The "Next.js full-stack" option was removed.
- The output quality bar moved into `references/guardrails.md`; `SKILL.md`
  dropped to ~18.5k characters.
- The description claims priority over other planning and domain skills, but
  explicitly excludes frontend implementation and performance work.

### Fixed

- The scope guard now holds when a prompt says "design then scaffold": the
  boundary is stated first, no code is written, and the bundle is emitted.
- Phase 0 continues in the same turn when the idea is clear enough to design,
  instead of blocking on a reply that a single-turn run never gets.
- "Done" means the bundle exists on disk, not a chat summary.
- Third-party facts are labelled `[Verified]`/`[Unverified]`; Stripe and Google
  Calendar event mechanics were checked against the docs.

## [1.1.0] - 2026-12-07

### Added

- `SPEC.md` maintenance contract, AXIS eval scenarios, structural validator and
  the git repository.

### Changed

- `SKILL.md` split into a router plus five phase references (38.9k → ~19k chars).

## [1.0.0] - 2026-12-07

### Added

- Initial skill: guided interview, 12-section blueprint, artifacts, red team,
  self-check and gate.
