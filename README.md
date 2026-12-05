# Mean-square stability with distributed delay

Lean companion to *An enlarged sufficient region for mean-square stability of a stochastic difference equation with distributed delay*, by Davide Colleluori, Independent researcher.

[Paper (PDF)](https://github.com/Concretizzare/distributed-delay-mean-square-stability/releases/download/v1.0.0/paper.pdf) · [LaTeX source](https://github.com/Concretizzare/distributed-delay-mean-square-stability/releases/download/v1.0.0/paper.tex) · [Release](https://github.com/Concretizzare/distributed-delay-mean-square-stability/releases/tag/v1.0.0) · [Zenodo preprint](https://doi.org/10.5281/zenodo.24702338)

We prove that the union of Shaikhet’s sufficient region (2.5) and a quadratic test is sufficient for uniform exponential mean-square stability under lagged conditional noise moments. Strict enlargement follows from `h = 1`, `a₀ = a₁ = 1/4`, `b = 1/1000`, and `σ = 9/10`. The statement addresses the sufficient-region alternative in §2 of the source article. The exact necessary and sufficient stability boundary is open. [Source article](https://doi.org/10.15559/24-VMSTA253) · [Specification audit](https://github.com/Okidoki9903/unsolved-science/pull/2393)

## Verify the proof

Install Elan and use the Lean and Mathlib versions pinned in `lean-toolchain` and `lake-manifest.json`.

```sh
lake exe cache get
lake env lean --trust=0 FORM21572.lean
```

The main declarations are `Form21572.sufficientRegion_stable`, `Form21572.shaikhetRegion_ssubset`, `Form21572.strictly_beyond_old` and `Form21572.exists_solution_of_interval_history`. The catalog checker verified this source and completed an axiom audit on 175 declarations. The Lean source checksum is recorded in `SHA256SUMS`.

## Contributions and use of AI

Davide Colleluori directed the project and submitted the result. OpenAI Codex agents developed the derivations and the Lean formalization, and drafted the manuscript. A separate Codex session recompiled the Lean proof and replayed it in the Lean kernel.

## Licenses

The Lean source is available under [Apache 2.0](LICENSE). The manuscript PDF and LaTeX source are available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The release includes the full manuscript license and checksums. See `CITATION.cff` for citation details.
