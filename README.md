# Impact Succès ERP

Enterprise Resource Planning system designed for a network marketing (direct sales) company —
built to replace spreadsheets and manual tracking with a single multi-office platform for sales,
stock, client relationships, distributor networks, and invoicing.

![banner](./assets/banner.svg)

> Because this project contains proprietary business logic, the source code is private.
> This repository focuses on the engineering process, software architecture, technical
> decisions, and project outcomes.

---

## Overview

Impact Succès runs a network marketing business: a small team of owners manages several
physical offices, each staffed by managers and sellers, who in turn manage their own network of
distributors and clients. Before this system existed, all of it — sales, stock levels, client
appointments, distributor commissions, invoices — lived across notebooks, WhatsApp threads, and
spreadsheets that nobody fully trusted.

I designed and built the ERP that replaced that: a multi-tenant back-office covering sales,
inventory, client relationship management, distributor tracking, KPI reporting, automated
invoicing, and a subscription/billing layer for the company itself to license the software to
other offices. The system is in active use, not a demo.

## The Business Problem

The company's day-to-day was constrained by:

- **Several customer models at once** — direct clients and network distributors, each with
  different pricing, tracking, and follow-up needs, managed through the same tools.
- **Several levels of hierarchy** — owners overseeing multiple offices, managers per office,
  sellers under managers, distributors under sellers — with no system enforcing who could see or
  touch what.
- **Fully manual tracking** — stock restocking, sales, cash movements, and charges were
  reconciled by hand, office by office, with no shared source of truth.
- **No visibility** — no dashboard, no KPIs, no way to compare performance across offices or
  track goals over a period.
- **Invoicing made manually every time** — no template, no consistency, no automation.

## The Solution

I designed a single web application structured around the company's real hierarchy — owner,
office, manager, seller, distributor, client — rather than a generic CRM bent to fit. Each
office operates independently, but owners and managers see rollups across every office they're
responsible for.

The system is organized around a few pillars:

- **Sales & stock**, tied together so a sale updates inventory and feeds the KPI dashboard in
  the same flow.
- **Client management** with tagging, appointment scheduling, and a follow-up
  report history per client — so a seller's relationship with a client survives staff turnover.
- **Distributor network tracking**, separate from direct clients, reflecting how network
  marketing actually works.
- **A KPI dashboard** with configurable goals per office/manager, filterable by period, seller,
  product, and payment mode.
- **An invoicing engine** built specifically for this business rather than wired to a generic
  billing library — see [Challenges](docs/challenges-and-decisions.md) for why.
- **A subscription/billing layer** so the ERP itself can be licensed and metered per owner,
  independent of the ERP's own invoicing feature for its clients.

I did not design this as "a CRM with an ERP module bolted on." I designed it as the company's
actual operating model, digitized.

## Core Features

✅ Multi-office, multi-role access (owner / manager / seller)
✅ Inventory & restocking (appro) management
✅ Sales tracking, tied to stock and KPIs
✅ Client management — tags, appointments, follow-up reports
✅ Distributor network management
✅ Configurable KPI dashboard & goals, filterable by office / period / product
✅ Charges & cash-out tracking
✅ Custom invoicing engine with template editor
✅ Subscription & billing layer for the platform itself
✅ Cross-tenant super-admin console
✅ WhatsApp messaging surface (client-facing conversations, integration in progress)

## What I Personally Designed

✔ Functional analysis and role/permission model
✔ Database schema and validation model (Joi-based contracts across every entity)
✔ Backend architecture (Express, service/route separation, multi-tenant boundaries)
✔ A custom document layout & rendering engine for invoices (see below)
✔ Frontend architecture (feature-first React/TypeScript structure)
✔ KPI/reporting engine (filtering, aggregation, goals)
✔ Deployment topology and environment configuration

## System Architecture

```
Browser
  ↓
React 19 + TypeScript (feature-first)
  ↓
Axios — single centralized API client
  ↓
Express (Node.js)
  ↓
PostgreSQL (Neon, serverless)
  ↓
Deployed: frontend (static SPA) / backend (Node service)
```

![system architecture](./diagrams/system-architecture.svg)

Each business entity — owner, office, manager, seller, client, distributor, sale, stock item,
invoice — is validated through a shared schema layer before it ever reaches the database. Access
is scoped by role and by office at the query level, not just hidden in the UI: a seller's data
never enters the same response as another office's, regardless of what the frontend requests.

See [`docs/architecture.md`](docs/architecture.md) and
[`docs/security-and-access-model.md`](docs/security-and-access-model.md) for the full detail.

## The Invoicing Engine

One piece of this system I'd single out: instead of wiring a generic PDF library directly to a
fixed template, I built a small layout engine — text metrics, positioning, HTML rendering, then
PDF export — so invoice templates could be edited (fonts, layout, branding) without touching
code. It exists because the business needed multiple invoice formats per office, and hardcoding
each one wasn't sustainable.

```
Template definition
  ↓
Layout engine (text metrics + positioning)
  ↓
HTML render
  ↓
PDF export
  ↓
Stored asset (logo / watermark support)
```

![invoice engine flow](./diagrams/invoice-engine-flow.svg)

## Challenges

One of the biggest challenges was designing a multi-tenant architecture while keeping the system
flexible enough to support two fundamentally different customer models — direct clients and
network distributors — without either one becoming a special case bolted onto the other's data
model.

A second, unrelated challenge: building a document rendering pipeline (layout, text metrics,
HTML, PDF) from scratch rather than accepting the rigidity of an existing invoice template
library, so non-technical staff could eventually customize invoice templates themselves.

Full write-up, including the trade-offs I chose *not* to take: [`docs/challenges-and-decisions.md`](docs/challenges-and-decisions.md).

## Lessons Learned

This project highlighted the importance of software architecture *before* implementation —
several of the hardest bugs and refactors came directly from decisions made too early, before the
multi-tenant model was fully thought through.

It directly inspired **DELSA**, a descriptive language I am currently developing to improve
software architecture design before a single line of implementation code gets written.

More detail: [`docs/lessons-learned.md`](docs/lessons-learned.md).

## Documentation

- [`docs/functional-analysis.md`](docs/functional-analysis.md) — roles, entities, business rules
- [`docs/architecture.md`](docs/architecture.md) — stack, deployment, technical decisions
- [`docs/database-design.md`](docs/database-design.md) — data model and relations
- [`docs/security-and-access-model.md`](docs/security-and-access-model.md) — auth & multi-tenant isolation
- [`docs/challenges-and-decisions.md`](docs/challenges-and-decisions.md)
- [`docs/lessons-learned.md`](docs/lessons-learned.md)
- [`docs/roadmap.md`](docs/roadmap.md)

## Media

- Screenshots: [`screenshots/`](screenshots/)
- Demo video: [`videos/demo.mp4`](videos/demo.mp4)
