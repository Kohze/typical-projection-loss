# Typical projection loss and Gaussian limits of optimal transport displacements

**Robin Gounder** (Vaionex Corporation) and **Samuel Schmidt** (Vaionex Corporation and Cornell University)

Correspondence may be sent to [robin@vaionex.com](mailto:robin@vaionex.com).

Research preprint · 21 December 2026 · 14 pages

[Read the PDF](https://github.com/Kohze/typical-projection-loss/releases/download/v1.0.0/Typical-Projections.pdf) · [LaTeX source](Typical-Projections.tex) · [BibTeX](Typical-Projections.bib) · [Source package](https://github.com/Kohze/typical-projection-loss/releases/download/v1.0.0/Typical-Projections-source.zip) · [Release](https://github.com/Kohze/typical-projection-loss/releases/tag/v1.0.0)

## Result and scope

In families of finite-support laws, we obtain the sharp order of projection loss for almost every parameter. The least support size for unbounded loss is five in the plane and 2d + 2 in higher dimensions. Under amplification, the normalized quadratic displacement has Gaussian subsequential limits.

The typicality statement concerns parameters and exceptional subsequences of sample sizes. The proof uses the companion projection estimate and exponential mixing.

## Reproduction

Compile `Typical-Projections.tex` in this directory with pdfLaTeX three times. The source is self-contained and uses the standard article class. The references are included in the file.

Run `python -B verify.py` in this directory and compare the output with [checks.txt](checks.txt). Use Python 3.11 with assertions enabled. The tested scientific Python versions are listed in the [environment section](#environment).

The [shared Lean guide](lean/README.md) maps results to their formal statements. From that folder run `python verify.py --cache --replay`. The project has 33 proof modules and 154 named declarations across the six manuscripts. These checks cover selected arguments.

## Environment

A TeX distribution with pdfLaTeX, Latin Modern, the AMS packages, mathtools, geometry, hyperref, microtype, booktabs and TikZ suffices for the paper. The reference Python environment used Python 3.11.5, NumPy 1.26.4, SciPy 1.11.1, SymPy 1.14.0, mpmath 1.3.0 and python-flint 0.9.0. Only the packages imported by each program are required. Printed floating point values can differ between platforms. Formal checks use Lean 4.34.1 with the mathlib revision pinned in the package. They cover selected results. A complete formalization of the manuscript remains open.

## Files and history

This edition is also part of the [21 December collection](https://github.com/Kohze/mathematics-manuscripts-2026-12-20/releases/tag/transport-papers-2026-12-21). The collection and this paper release use identical PDFs and LaTeX sources. An [earlier edition](https://github.com/Kohze/mathematics-manuscripts-2026-12-20/releases/tag/transport-audit-2026-12-21) remains available.

The [repository manifest](SHA256SUMS) covers tracked files other than itself. The manifest on the release page covers the individual downloads. The source package has a separate manifest, and includes the paper as it appears in the collection. Run the following to verify the GitHub release attestation.

```sh
gh release verify v1.0.0 --repo Kohze/typical-projection-loss
```

## Disclosure

OpenAI tools assisted with mathematical development, computation and manuscript preparation. Each manuscript describes the role of this assistance. These are research preprints. Independent mathematical review and assessment of priority remain outstanding.
