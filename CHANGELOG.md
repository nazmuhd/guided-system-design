# Changelog

All notable changes to this skill are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses
[semantic versioning](https://semver.org/spec/v2.0.0.html).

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
