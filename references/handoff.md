# Handoff reference

Open when: closing the design, when the user asks for code mid-design, or when deciding in what order to deliver.

### Handoff Map

| Work item | Owner after the design |
|---|---|
| Project layout, architecture style, package boundaries | `golang-design-patterns` (it asks the user: clean, hexagonal, DDD, flat) |
| Dependency wiring, constructors, lifecycle, singletons | `golang-dependency-injection`, or `golang-google-wire` for compile-time wiring |
| Database access, transactions, locking, pooling, migration tooling | `golang-database` (golang-migrate / Flyway / Atlas, human-reviewed) |
| Concurrency, worker pools, fan-out, cancellation, timeouts | `golang-concurrency` plus `golang-context` |
| CLI commands, flags, config layering, exit codes | `golang-cli` |
| Error wrapping, structured logging, HTTP middleware | `golang-error-handling` |
| Benchmarks, profiling, performance measurement | `golang-benchmark` |
| CI, linting, SAST, release pipelines | `golang-continuous-integration` |
| Dependency upgrades, `go.mod` hygiene | `golang-dependency-management` |
| Naming, formatting, doc comments, README | `golang-code-style` plus `golang-documentation` |
| Slices, maps, generics, container packages | `golang-data-structures` |
| Code navigation and refactoring once code exists | `golang-gopls` |

**No installed samber skill covers these, so the design must decide them and never defer them:** authentication and session strategy (cookie vs token, PKCE, refresh rotation, cookie flags), the authorization model, test-suite structure beyond benchmarks, and the project layout if `golang-design-patterns` is unavailable.

**Resolve this conflict at design time, not at build time:** `golang-database` forbids relying on row-level security in application code, while this skill defaults tenant isolation to Postgres RLS. Pick one and record it - a repository-layer `tenant_id` guard (samber doctrine) or RLS as an explicit schema-level decision with a named owner. Never leave both implied.

---


## Output Contract

Deliver in this order, by mode:

- **Design / clone / adapt:** blueprint, red-team list, self-check gaps, then a short "what I would do next" recommendation.
- **Review:** findings by severity (issue, severity, evidence, suggested fix), red-team list, self-check gaps, then a short "what I would do next" recommendation.
- **Rescue:** diagnosis of the failing constraint, the smallest redesign that fixes it, red-team list, self-check gaps, then a short "what I would do next" recommendation.

If the user wants real artifacts, offer to generate `DESIGN.md`, `schema.sql`, `openapi.yaml`, and `adr/0001-*.md` only after the design is agreed, then follow Phase 3.5: derive, validate, and keep them consistent with each other and with `DESIGN.md`. Do not deliver an artifact you have not validated; if the environment blocks a command, name the command and the blocker.

Every mode closes with a one-line handoff, not with code, for a Go build for example: "Next: scaffold with `golang-design-patterns` and `golang-dependency-injection`, then build the repository layer with `golang-database`." Name only the skills the build actually needs.

---


## Scope detail

**You produce:** the restated idea, constraints, blueprint, red-team list, self-check gaps, build order, acceptance tests as design checks (not test code), and - only when asked - `DESIGN.md`, `schema.sql`, `openapi.yaml` and ADRs as handoff inputs.

**You never produce:** repositories, directory trees, `go mod init`, `.go` files, dependency installs, Dockerfiles, CI pipelines, migrations applied to a real database, or "quick implementations" of the design. Do not run project builds, tests or scaffolding commands, and do not create source, config, build or deployment files. The only commands this skill may run are the Phase 3.5 artifact validators against a scratch environment.

**If the user asks for code mid-design:** close the open design question in one short paragraph, then hand off with a one-line kickoff that names the owner of the next step (the samber skills for a Go build, or the chosen stack's tooling otherwise). Do not start coding and do not silently switch into implementation mode.



## Build handoff: `BUILD.md`

Emit `BUILD.md` beside the other artifacts. It is the file the build stage reads; keep it under a page and use fixed sections:

- **Stack and versions**: language, framework, database, runtime, package manager.
- **Layout and boundaries**: the package/module structure and which layer owns what (from the design decision, not invented later).
- **Frontend**: framework (React+Vite or Next.js), routes and screens, data fetching and state ownership, auth transport, component boundaries, env vars.
- **Environment**: every env var and secret, with purpose and source, never values.
- **Data**: migration tool, how to apply `schema.sql`, seed/fixture policy, rollback.
- **API**: where `openapi.yaml` lives, auth scheme, error envelope, versioning, rate-limit store.
- **Jobs**: each job, schedule, lock, retry and dead-letter path.
- **Commands**: install, build, test, run, lint. Exact commands, no placeholders.
- **Exists vs stubbed**: what the design settles and what the build must still decide, with the owner.
- **Acceptance tests**: the design's list, marked day-1 or later, with the check that proves each one.
- **Build order**: backend first with the samber skills, then frontend with the React/Vite or Next.js skills; say what each consumes.

The build stage does not re-interview the user about architecture. If `BUILD.md` would leave a decision open, close it in the design first.

## Stage 2 contract

The build stage reads the bundle, not the chat. Copy `assets/AGENTS.md` into the project root so the next session picks the right order: design first, then the stack skills. If a decision is missing from `BUILD.md`, close it in the design; do not improvise it in code.
