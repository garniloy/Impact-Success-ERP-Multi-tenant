# Lessons Learned

## Architecture Decided Late Is Architecture Paid For Twice

The multi-tenant model — owner, office, manager, seller, and how scope should propagate through
every entity — wasn't fully settled before the first features were built. It got tightened up
over time, but every tightening pass meant revisiting code that had already been written against
a looser assumption. None of these were catastrophic individually; cumulatively, they were the
single biggest source of rework in the project.

The lesson wasn't "plan everything upfront and never adapt" — the business itself was still
clarifying its own model as the tool got built. The lesson was narrower: **the cost of an
architectural decision made late is not the decision itself, it's re-deriving everything that
was built on top of the old assumption.** The earlier a structural question gets a real answer
(even a wrong one that gets corrected consciously), the cheaper it is to fix.

## This Is Why DELSA Exists

That experience is what led me to start working on **DELSA**, a descriptive language for
specifying software architecture *before* implementation begins — a way to make the structural
decisions (entities, boundaries, scope propagation, ownership) explicit and reviewable as
artifacts of their own, rather than something that only becomes visible once it's already
encoded across a few hundred files.

Impact Succès ERP is the project that made the problem concrete enough to want to solve it
directly, rather than just "being more careful next time."

## On Building Infrastructure vs. Using It

The invoicing engine is the clearest example: building it took longer than integrating an
existing library would have. It was the right call for this project's actual requirements
(office-specific, editable templates), but it reinforced a rule I now apply more deliberately —
**build custom infrastructure only when the requirement is genuinely structural, not because
it's more interesting to build.** The distributor/client separation was the same kind of call in
the other direction: resisting a shortcut that looked convenient but would have quietly cost more
later.
