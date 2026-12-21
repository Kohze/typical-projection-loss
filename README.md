# Typical projection loss and Gaussian limits of optimal transport displacements

**Published research report** · 22 December 2026 · 14 pages · v1.0.1

**Robin Gounder** (Vaionex Corporation) and **Samuel Schmidt** (Vaionex Corporation and Cornell University)

Correspondence may be sent to [robin@vaionex.com](mailto:robin@vaionex.com).

[Read the PDF](Typical-Projections.pdf) · [LaTeX source](Typical-Projections.tex) · [BibTeX](Typical-Projections.bib) · [Source archive](https://github.com/Kohze/typical-projection-loss/releases/download/v1.0.1/Typical-Projections-source.zip) · [Immutable release](https://github.com/Kohze/typical-projection-loss/releases/tag/v1.0.1) · [Zenodo](https://zenodo.org/records/25504871)

## Result and scope

In families of finite-support laws, we obtain the sharp order of projection loss for almost every parameter. The least support size for unbounded loss is five in the plane and 2d + 2 in higher dimensions. Under amplification, the normalized quadratic displacement has Gaussian subsequential limits.

The typicality statement concerns parameters and exceptional subsequences of sample sizes. The proof uses the companion projection estimate and exponential mixing.

## Reproduction

Compile `Typical-Projections.tex` in this directory with pdfLaTeX three times. The source is self-contained and uses the standard article class. The references are included in the file.

Run `python -B verify.py` in this directory and compare the output with [checks.txt](checks.txt). Use Python 3.11 with assertions enabled. The tested scientific Python versions are listed in the [environment section](#environment).

The [shared Lean guide](lean/README.md) maps results to their formal statements. From that folder run `python verify.py --cache --replay`. The project has 33 proof modules and 154 named declarations across the six manuscripts. These checks cover selected arguments.

## Environment

A TeX distribution with pdfLaTeX, Latin Modern, the AMS packages, mathtools, geometry, hyperref, microtype, booktabs and TikZ suffices for the paper. The reference Python environment used Python 3.11.5, NumPy 1.26.4, SciPy 1.11.1, SymPy 1.14.0, mpmath 1.3.0 and python-flint 0.9.0. Only the packages imported by each program are required. Printed floating point values can differ between platforms. Formal checks use Lean 4.34.1 with the mathlib revision pinned in the package. They cover selected results. A complete formalization of the manuscript remains open.

## Publication and verification

The authors published this report on 22 December 2026. This edition updates the publication details, citations and archival links. The mathematical results are unchanged from the [previous GitHub edition](https://github.com/Kohze/typical-projection-loss/releases/tag/v1.0.0).

Compile Typical-Projections.tex three times with pdfLaTeX. The archive includes the PDF, source, citation files and supporting material. See [CITATION.cff](CITATION.cff) for the preferred citation.

The repository and the release each have their own SHA256SUMS file. The source archive includes a manifest for its contents. To verify the GitHub release attestation, run

```sh
gh release verify v1.0.1 --repo Kohze/typical-projection-loss
```

## Disclosure

OpenAI tools assisted with mathematical development, computation and manuscript preparation. The report describes this assistance. Independent mathematical review and assessment of priority remain pending.
