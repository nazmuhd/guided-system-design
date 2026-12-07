# Project routing

For any new product, feature, backend, schema or API:

1. Run the **guided-system-design** skill first. It produces `DESIGN.md`, `schema.sql`,
   `openapi.yaml`, `BUILD.md` and the ADRs.
2. Then implement with the stack skills — the samber Golang skills for a Go backend, the
   project's own Next.js tooling otherwise — starting from `BUILD.md`.
3. Do not re-interview the user about architecture. The bundle is the source of truth; if
   a decision is missing, close it in the design before writing code.

4. Frontend work — React/Next.js components, styling, performance, UI polish — goes to the
   Vercel React best-practices and shadcn skills. Do not re-run the design stage for it.

If a request says "design X and then build it", that is two stages, not one session.
