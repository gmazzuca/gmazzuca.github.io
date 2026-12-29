---
layout: post
title: Library of Local Parametrices
date: 2026-12-29 10:00:00-0600
description: An open online reference for 21 local model Riemann-Hilbert problems under one outward-ray convention.
tags: Riemann-Hilbert Lean-4 random-matrix-theory integrable-systems
categories: research
published: true
---

Local model Riemann-Hilbert problems are scattered across decades of papers with incompatible ray orientations, branch-cut placements, and normalizations at infinity. Tracing a single sign error back to an inward-oriented ray can cost days.

The **[Library of Local Parametrices](https://localparametrices.github.io/)** collects 21 of these models (fourteen $2 \times 2$ and seven higher-rank) in one DLMF-style reference. Every unbounded ray points outward from the singular point to $\infty$, with $+$ on the left, $-$ on the right, and $\Psi_+(\zeta) = \Psi_-(\zeta) J_k$. When this reverses a ray from a cited paper, the inverted jump $J_{\mathrm{out}} = J_{\mathrm{cl}}^{-1}$ is marked in bold red next to the classical one.

Each chapter includes an HTML page with contour diagrams and jump tables, a Python check script, and a [Lean 4 formalization](https://localparametrices.github.io/lean/index.html) of the main theorems. For the Painlevé and tacnode models, solution existence is assumed, except in the parabolic cylinder case of Painlevé IV and the one-point case of Painlevé V. The site also includes a [Degeneration Scheme](https://localparametrices.github.io/degenerations.html) and a [Uses and Guides](https://localparametrices.github.io/models.html) index.

None of the mathematics is original, and we found no errors in the source papers: please cite the primary papers first. I thank Tamara Grava and Tom Claeys for their comments and suggestions. Missing models, typo reports, and Lean contributions can be submitted directly on [the site](https://localparametrices.github.io/).
