# Database Design

## Approach

Every entity in the system is defined twice, deliberately: once as a validation schema (the
contract for what's allowed in), and once as a table (the contract for what's stored). Keeping
these as explicit, separate definitions — rather than inferring one from the other — made it
possible to evolve validation rules (stricter password policy, new required fields) without
silently changing what the database would accept from anywhere else in the codebase.

![database schema](../diagrams/database-schema.svg)

## Core Entities & Relations

```
Owner ──< Office ──< Manager ──< Seller ──< Client
                              │           └──< Distributor
                              ├──< Stock
                              ├──< Sale
                              ├──< Charge
                              ├──< CashOut
                              ├──< Goal
                              └──< Appro (restock)

Client ──< ClientRDV (appointment)
       └──< ClientReport (follow-up history)

Owner ──< ClientTag (owner-managed taxonomy)
Owner ──< InvoiceTemplate
Owner ──< Subscription
```

## Notable Modeling Decisions

- **IDs as strings with pattern constraints**, not auto-increment integers, for people-facing
  entities (owner, manager, seller) — these IDs double as the identifiers used across the
  network-marketing hierarchy (e.g. a seller's `upline` reference), so they needed to be stable
  and human-referenceable, not just internal database keys.
- **`office: '*'`** as a sentinel value for an owner's cross-office scope, rather than a nullable
  foreign key — makes "this user sees everything" an explicit, queryable value instead of an
  absence of a constraint.
- **Client vs. Distributor as separate schemas**, not a shared "Person" table with a type flag —
  a client's required fields (age, sex, tag) and a distributor's (upline, office) diverge enough
  that a shared table would need most fields to be optional for both, losing validation
  strictness on each.
- **Appointments and follow-up reports as separate entities**, both hanging off `Client`, rather
  than a single "interaction log" — an appointment has a scheduling lifecycle
  (`planifie`/`effectue`/`annule`/`reporte`); a report is a free-text record of what happened.
  Conflating them would have forced one of the two models to carry fields it doesn't need.
- **Goals as directional records** (`position: up|down`, a `value`, a `ref`, a `period`) rather
  than one schema per KPI type — new KPIs can be tracked without a schema change, at the cost of
  the dashboard needing to interpret `ref` correctly.

## Multi-Tenant Boundary at the Data Layer

Every query that returns office- or owner-scoped data is written to filter by that scope
explicitly, rather than relying on the frontend to only ask for its own data. This is covered in
detail in [`security-and-access-model.md`](security-and-access-model.md).
