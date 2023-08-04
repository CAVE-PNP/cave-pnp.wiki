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
  - [Claimed Solutions of $P$ vs $NP$](papers)
  - [Meta Results on Proofs Surrounding $P$ vs $NP$](meta-results)
- [Sources, Resources, Literature and Further Reading](sources)

## Meta

### Math Markup in Markdown

GitHub supports $\LaTeX$ math markdown using MathJax.
See the examples [here](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions).
