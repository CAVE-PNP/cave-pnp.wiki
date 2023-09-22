# Project Notes

The first challenge will be the selection of a suitable proof assistant.
Initial research by Stefan Rass resulted in the two preliminary candidates
Isabelle/HOL and Coq.
They seem similar in many respects, both having a refined set of features
and both having been in development for more than 30 years,
with an active community and steady support.

As outlined in the [Comparison](isa-vs-coq), Coq is easier to use
for small-scale precise manipulation (for example, rewriting the current
proof goals) and Isabelle provides powerful automatic solvers that
help prevent small-scale manipulations from being necessary.

## Contents

- Proof Assistants
  - [Isabelle Overview](isabelle/overview)
    - [Useful Settings](isabelle/settings-tweaks)
    - [Simpl](simpl-notes)
      (imperative program verification framework for Isabelle)
  - [Coq Overview](coq)
  - [Comparison of Isabelle and Coq](isa-vs-coq)
- P vs NP
  - [Claimed Solutions of _P_ vs _NP_](papers)
  - [Meta Results on Proofs Surrounding _P_ vs _NP_](meta-results)
- [Sources, Resources, Literature and Further Reading](sources)