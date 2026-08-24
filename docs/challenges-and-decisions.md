# Challenges & Decisions

## Challenge 1 — Two Customer Models, One System

The business runs on two relationships that look similar from a distance but aren't: direct
clients (who buy) and distributors (who resell within the network-marketing structure, with
their own upline). The tempting shortcut was a single "Person" entity with a type flag. I didn't
take it.

**Why not:** a shared entity would have needed almost every field to be optional for one side or
the other — a client's age/sex/tag fields are meaningless for a distributor's upline reference,
and vice versa. That optionality would have quietly disabled the validation layer's usefulness
for both. Keeping them as separate schemas cost some duplication in the API surface, but kept
every entity's contract strict and meaningful.

**Trade-off accepted:** any feature that touches "a person in the system" generically (e.g. the
messaging surface) has to explicitly handle both cases rather than iterating over one shared
list. More code at the edges; fewer silent bugs in the middle.

## Challenge 2 — Building an Invoicing Engine Instead of Using One

Early on, the obvious path was: pick a PDF library, hardcode one invoice layout, move on. That
broke down almost immediately — different offices needed different branding, layouts, and
languages on their invoices, and "hardcode a new template per office" doesn't scale past the
second office.

**What I built instead:** a small layout engine — text metrics and positioning logic, an HTML
rendering stage, then a PDF export stage — so an invoice template becomes data (positions,
fonts, branding assets) rather than code. It's a meaningfully bigger upfront investment than
calling a PDF library directly.

**Why it was worth it:** it decouples "add a new invoice format" from "ship a code change,"
which matters a lot for a platform meant to serve multiple offices with different needs, and
eventually multiple owner accounts as a licensed product.

**Trade-off accepted:** the engine itself now needs to be maintained as a small piece of
infrastructure — text metrics and layout math are not trivial to get pixel-perfect, and this is
by far the most complex, most carefully tested part of the codebase.

## Challenge 3 — Sequencing the WhatsApp Integration

The UI for a messaging surface was built ahead of the actual WhatsApp connection (via Waha).

**Why:** wiring a third-party messaging integration directly into the core sales/client flows
before those flows were stable would have meant every WhatsApp API hiccup risked destabilizing
the parts of the system the business depended on daily. Building the navigation and UI shell
first, with the real connection sequenced afterward, kept the two failure domains separate
during the riskiest period of development.

**Trade-off accepted:** a feature that's visibly "not finished yet" in the interface, in exchange
for not coupling the ERP's reliability to a third-party service's reliability while the core
product was still being proven out.

## A Decision I'd Revisit

Some newer internal-admin routes (subscription management, in particular) were shipped ahead of
their own auth middleware, trusting a caller-supplied identifier instead. It was a reasonable
call for an internal-only surface under time pressure, but it's the one shortcut in this project
I'd go back and close first, before it has a chance to matter.
