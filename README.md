# Extreme Laws under Finite Independence and the Information in a Scaling Limit

**Zhouding Liu** · Preliminary Research Draft — Version 1.0 · December 24, 2026

[Read the nine-page paper (PDF)](Extreme_Walks.pdf) · [LaTeX source](Extreme_Walks.tex)

## Research question

Which distributions can appear on the first few coordinates of an extreme law of k-wise independent Bernoulli variables? The paper addresses [Section 5, Question 1 of Benjamini, Gurel-Gurevich and Peled](https://arxiv.org/abs/1201.3261) by allowing the ambient dimension to vary.

## Results in the draft

- **Theorem 1.1** characterizes the projections of vertices for rational bias and establishes density in total variation for every bias in the open unit interval.
- **Theorems 2.1 and 2.2** study weak path limits of triangular arrays. Restricting each row to a vertex preserves the set of possible limits. For k ≥ 4 the paper gives a criterion in terms of nonnegative polynomials.
- **Theorem 5.1 and Corollary 5.2** connect exposed faces of infinite sign laws with compatible Brownian observations and compact metrizable convex sets. The construction recovers an encoded experiment from arbitrarily short initial segments of a limiting path.

The paper distinguishes finite-dimensional projections from enumeration in a fixed dimension. The germ decoder recovers the whole encoded experiment and does not preserve its original chronology.

## Related preprints

Corollary 5.3 uses the main theorems of both preprints.

- [Scaling limits of stationary walks with k-wise independent steps](https://doi.org/10.5281/zenodo.25565942)
- [Initial information and the laws of solutions to stochastic differential equations](https://doi.org/10.5281/zenodo.25551607)

## Build

Run `pdflatex Extreme_Walks.tex` twice with the AMS article class installed.

**Keywords** — k-wise independence, Bernoulli distributions, extreme points, random walks, scaling limits, exposed faces, Brownian motion, initial information.
