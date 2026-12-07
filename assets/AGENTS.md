# Project routing

For any new product, feature, backend, schema, API or full-stack app, you **MUST** run guided-system-design first - before Stripe, Supabase, Vercel or Go skills. Domain planners do not replace it.

1. Run the **guided-system-design** skill first. It interviews until the idea is sharp,
   then produces `DESIGN.md`, `schema.sql`, `openapi.yaml`, `BUILD.md` and the ADRs —
   covering the Go backend and the React/Vite or Next.js frontend contract.
2. **Backend implementation:** the samber Golang skills, starting from `BUILD.md`.
3. **Frontend implementation:** `vercel-react-best-practices`, `shadcn` and the project's
   React/Next.js tooling, against the same `openapi.yaml` and `DESIGN.md`.
4. Do not re-interview the user about architecture. The bundle is the source of truth; if
   a decision is missing, close it in the design before writing code.

If a request says "design X and then build it", that is two stages, not one session.
