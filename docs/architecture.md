# Architecture

## Stack

**Frontend**
- React 19 + TypeScript, built with Vite
- Feature-first structure: each business domain (`vente`, `stock`, `clients`, `distributeurs`,
  `dashboard-stats`, `subscription`, `super-utilisateur`, `messagerie`, `document-editor`,
  `formulaires`, `charges-cashout`, `marketing`...) is a self-contained folder with its own
  components, hooks, services, and types — rather than splitting by technical layer
  (`components/`, `hooks/`, `services/` globally), which becomes unmanageable once the number of
  screens grows past a handful.
- Zustand for shared state (auth, errors, notifications, subscription), `useImmer` for local
  complex state
- Recharts for the KPI dashboard, GSAP for interaction/motion
- A single centralized Axios client with interceptors, replacing what had been a hardcoded API
  URL duplicated across roughly fifteen files

**Backend**
- Node.js + Express
- PostgreSQL (Neon, serverless) as the primary datastore, accessed through a thin query-execution
  layer rather than a full ORM — deliberate, given how tightly the multi-tenant scoping needed to
  be controlled at the query level
- Joi for request/schema validation across every entity
- JWT authentication via httpOnly, sameSite cookies, with sliding-expiration refresh on each
  authenticated request
- A custom-built document engine (layout, HTML rendering, PDF export) for invoice generation —
  see the dedicated section in the main README and in
  [`challenges-and-decisions.md`](challenges-and-decisions.md)

**Deployment**
- Frontend: static SPA build, deployed with client-side routing fallback (all routes served
  `index.html`, standard SPA hosting pattern)
- Backend: Node service, deployed as a standalone API consumed by the SPA over HTTPS

```
Browser
  ↓
React SPA (static hosting, client-side routing)
  ↓ HTTPS / REST
Express API (Node service)
  ↓
PostgreSQL (Neon)
```

## Why This Stack

- **PostgreSQL over a document store**: the domain is inherently relational — owners, offices,
  managers, sellers, clients, and sales all reference each other, and the reporting layer
  (KPIs, goals, filters across multiple dimensions) benefits directly from relational querying
  rather than application-side joins.
- **A thin query layer instead of a full ORM**: multi-tenant boundaries (an office's data must
  never leak into another office's response) needed to be explicit and auditable at the query
  level. An ORM's abstraction made that harder to verify by inspection, not easier.
- **Feature-first frontend structure**: the alternative (global `components/`, `services/`,
  `hooks/` folders) works for small apps and stops working once you have a dozen business
  domains sharing a codebase — every change starts requiring you to touch four unrelated
  top-level folders. Feature-first keeps a business domain's frontend surface area
  self-contained.
- **A custom invoicing engine instead of a template library**: covered in depth in
  [`challenges-and-decisions.md`](challenges-and-decisions.md) — the short version is that the
  business needed office-specific, editable templates, not a single fixed layout.

## Data Flow Example — A Sale

1. Seller submits a sale (product, quantity, office) from the frontend.
2. Request hits the JWT auth middleware — validates the cookie, refreshes it, attaches the
   decoded identity to the request.
3. Joi schema validates the payload shape before any database call.
4. The sale is recorded, stock is decremented for that office, and the KPI aggregation for that
   office/period becomes queryable on the next dashboard load.
5. If the sale triggers an invoice, the document engine renders it from the office's active
   template and stores the resulting asset.

No step trusts the frontend's claim about which office or role is making the request beyond
what the verified JWT payload says.
