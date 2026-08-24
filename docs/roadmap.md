# Roadmap

## In Progress

- **WhatsApp integration (via Waha)** — the messaging surface and navigation are built; the
  live connection to send/receive real conversations is the next step, sequenced deliberately
  after the core ERP flows were stable.
- **Invoice template editor** — moving template editing from "developer edits layout data" to
  a UI a non-technical office manager can use directly.

## Next Iterations

- **Configurable permission matrix** — moving beyond the structural owner/manager/seller roles
  toward per-action permissions, once the org structures using the platform get varied enough
  to need it.
- **Auth hardening on internal-admin routes** — closing the gap noted in
  [`challenges-and-decisions.md`](challenges-and-decisions.md) around routes that currently trust
  a caller-supplied identifier rather than a verified session.
- **Automated tests around multi-tenant boundaries** — the highest-value place to invest in
  regression protection, since scope-isolation bugs are the kind that stay silent until they're
  serious.

## Longer-Term Direction

- Extending the subscription/billing layer so the ERP can be offered as a licensed product to
  other network-marketing companies beyond the original one it was built for — the multi-tenant
  foundation was designed with this in mind from early on, not retrofitted.
