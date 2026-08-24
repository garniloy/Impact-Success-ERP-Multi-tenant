# Functional Analysis

## Roles & Hierarchy

The system mirrors the company's real organizational structure rather than a generic
role/permission table:

| Role | Scope | Can see |
|---|---|---|
| **Owner** | Cross-office | Every office they own, all managers, all sellers, consolidated KPIs |
| **Manager** | Single office | Their office's sales, stock, clients, distributors, goals |
| **Seller** | Assigned scope within an office | Their own clients, sales, and distributor network |
| **Super-user** (internal) | Cross-tenant | Platform-level administration across every owner account |

An owner is not just "a manager with more rights" — office assignment, KPI rollups, and
subscription billing are all modeled around the owner as the billing and reporting unit, with
offices as their subdivisions.

## Core Entities

- **Owner** — top-level account holder, billed for the platform subscription
- **Office** — a physical branch, tied to one owner
- **Manager** — runs one office, tied to an owner (with an `owner` boolean flag distinguishing
  owner-as-manager from delegated managers)
- **Seller** — works under a manager, has an `upline` reference into the distributor hierarchy
- **Client** — direct customer, tagged, with appointment (`rendez-vous`) and follow-up report
  history
- **Distributor** — network-marketing participant, tracked separately from direct clients
- **Stock** — inventory per office
- **Sale** — links a product, quantity, office, and manager; feeds both stock and KPIs
- **Charge / Cash-out** — fixed or variable business expenses and cash movements per office
- **Goal** — a target value (up/down) per office/manager/period, used to drive the KPI dashboard
- **Invoice / Invoice Template** — generated documents, customizable per office

Every entity above is enforced through an explicit validation schema before it reaches the
database — not left to convention or client-side trust.

## Business Rules Worth Noting

- A client and a distributor are **not the same entity with a flag** — they have distinct
  schemas and distinct relationships to sellers, because the business treats them as genuinely
  different relationships (a client buys; a distributor resells and reports upline).
- Appointments (`rendez-vous`) carry their own status lifecycle
  (`planifie` → `effectue` / `annule` / `reporte`), separate from the free-text follow-up
  reports attached to a client, so scheduling and history don't get conflated.
- Client tags are **owner-managed**, not global or per-seller — an owner defines their own
  taxonomy of client tags across all their offices.
- Goals are directional (`up` or `down`) — the same mechanism drives "grow this KPI" and "reduce
  this KPI" targets, rather than needing two separate goal systems.

## What Was Explicitly Out of Scope (v1)

- Full WhatsApp Business API integration — the messaging surface exists in the UI, but the
  actual connection (via Waha) was deliberately sequenced after the core ERP, to avoid coupling
  a third-party integration's stability to the core business flows going live.
- Deep permission editing per manager/seller — roles are structural (owner/manager/seller), not
  yet a fully configurable permission matrix.
