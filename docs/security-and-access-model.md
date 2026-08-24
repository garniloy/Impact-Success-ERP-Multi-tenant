# Security & Access Model

## Authentication

- Session state is carried in a JWT stored as an **httpOnly, sameSite=strict** cookie — never
  exposed to client-side JavaScript, which closes off the most common XSS-based token theft
  vector.
- On every authenticated request, the token is re-verified and re-issued with a refreshed
  expiration, giving a sliding session window instead of a hard cutoff mid-use.
- In production, cookies are additionally marked `secure`, restricting transmission to HTTPS.

## Authorization / Multi-Tenant Isolation

Access is scoped at two levels:

1. **Role** — owner, manager, or seller, decoded from the verified JWT payload, not trusted from
   any client-supplied field.
2. **Office / Owner scope** — an owner's requests can span every office they own (`office: '*'`
   as an explicit sentinel); a manager or seller's requests are constrained to their own office.

The intent is that no request should be able to read or write another tenant's data by changing
a client-side parameter — scoping is meant to be enforced server-side, at the query level, not
only hidden in the UI. This is the area of the system I'd flag as needing the most ongoing
scrutiny as the platform grows: multi-tenant boundaries are easy to get right once and easy to
regress silently as new routes get added, so it's the first thing I'd put behind automated tests
in a v2.

## What's Deliberately Not Public

- Real customer, seller, and distributor data — every screenshot in this repository uses
  fabricated or anonymized sample data.
- Database credentials, JWT secrets, and third-party API keys — managed as environment
  configuration, not part of what's described here.
- The invoicing engine's template internals beyond the pipeline shape shown in the README — the
  specific layout logic is part of the proprietary implementation.

## Known Hardening Areas (Honest Assessment)

- Permissions today are structural (owner/manager/seller), not a fully configurable permission
  matrix — fine for the current team size, a real constraint if the company's org structure
  gets more irregular.
- Some integrations (subscription routes, in particular) were built without an auth middleware
  in front of them yet, relying on a caller-supplied identifier — acceptable for an internal
  admin-only surface at this stage, but explicitly on the list to lock down before opening any
  part of the platform to less trusted callers.
