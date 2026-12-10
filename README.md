# HodgeDisproof

[![certify.yml](https://github.com/BenFrohman/HodgeDisproof/actions/workflows/certify.yml/badge.svg?branch=main)](https://github.com/BenFrohman/HodgeDisproof/actions/workflows/certify.yml)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23627612.svg)](https://doi.org/10.5281/zenodo.23627612)

## Current official CI kernel certificate

[certificates/kernel-certificate-run47091999131-29159ca0/](certificates/kernel-certificate-run47091999131-29159ca0/) holds the unmodified CI artifact from [run 47091999131](https://github.com/BenFrohman/HodgeDisproof/actions/runs/47091999131) on commit `29159ca0` (main), whose Lean sources match this branch. Quoted from its files:
- `lean-toolchain: leanprover/lean4:v4.22.0`
- `Build completed successfully.`
- `RESULT: 0 hits`
- `AUDIT PASS: 6 theorems in 2 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- `RESULT: 3 of 3 modules replayed through the kernel, 0 failures`

The earlier certificate files in `certificates/` (run 43953903981) are kept unchanged as history.

## Kernel certificate

[certificates/CERTIFICATE.md](certificates/CERTIFICATE.md): commit `34af749`, `leanprover/lean4:v4.22.0`. `lake build` passes; the sorry/axiom scan finds 0 hits; **6 theorems depend only on `propext`, `Classical.choice`, `Quot.sound`**; 3 of 3 modules replayed through the kernel, 0 failures ([CI run](https://github.com/BenFrohman/HodgeDisproof/actions/runs/43938060415)).

**Author:** Benjamin Stanley Frohman (ORCID: [0009-0006-7068-3718](https://orcid.org/0009-0006-7068-3718))  
**Zenodo DOI:** [`10.5281/zenodo.23627612`](https://doi.org/10.5281/zenodo.23627612)  
**Copyright:** © 2026 Benjamin Stanley Frohman  
**License:** Apache License 2.0 (`LICENSE`, `NOTICE`)

Public type ledger of a *rational* Hodge counterexample.  
This repository does **not** claim that the rational Hodge conjecture is false.  
This repository does **not** claim the Clay Millennium Prize.

Preprint for Zenodo: [`preprint/Frohman-Rational-Hodge-Disproof-Type.md`](preprint/Frohman-Rational-Hodge-Disproof-Type.md)  
Title: **The Type of a Rational Hodge Counterexample**

## The news that is actually being released

1. The Clay sentence is the rational $\forall D\,\forall\gamma\,\exists z,\,\mathrm{cl}\,z=\gamma$.
2. Its constructive negation is a function. An explicit counterexample is a triple. Those are different Lean types.
3. They are classically equivalent (`Classical.choice` on the converse only).
4. Both types are empty here. No $D_{\mathrm{bad}}$, no $\gamma_{\mathrm{bad}}$.
5. Integral Hodge is a different sentence and is already false (Atiyah–Hirzebruch 1961; Kollár 1990).
6. On a very general high-degree fourfold in $\mathbb{P}^5$, Noether–Lefschetz gives $\Delta_{\mathrm{Hdg}}=0$, so there is nothing to miss.

## Pins

- branch / intended tag `priority-2026-09-24`
- branch / intended tag `clay-open`

See `docs/PRIORITY_TAG.md` and `docs/CLAY_TAG.md`.

## License and citation

Apache-2.0. Cite `CITATION.cff`. Do not cite this repository as a proof that Hodge is false.

## Zenodo archive

- [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23627611.svg)](https://doi.org/10.5281/zenodo.23627611) The Type of a Rational Hodge Counterexample — all versions: [10.5281/zenodo.23627611](https://doi.org/10.5281/zenodo.23627611); latest version: [10.5281/zenodo.23627612](https://doi.org/10.5281/zenodo.23627612)
- [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23867471.svg)](https://doi.org/10.5281/zenodo.23867471) The Type of a Rational Hodge Counterexample — all versions: [10.5281/zenodo.23867471](https://doi.org/10.5281/zenodo.23867471); latest version: [10.5281/zenodo.23905226](https://doi.org/10.5281/zenodo.23905226)
