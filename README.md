# A Counterexample to Thomassen's Conjecture on Subgraphs of Large Girth

[Article summary and original problem](https://littleproposition.github.io/03-partial-results/thomassen-counterexample/) · [Direct PDF](https://littleproposition.github.io/03-partial-results/thomassen-counterexample/Thomassen-counterexample.pdf) · [Project notes](https://github.com/LittleProposition/03-partial-results/blob/main/thomassen-counterexample/README.md)

**Working draft** · [Read the PDF](Thomassen-counterexample.pdf) · [LaTeX source](Thomassen-counterexample.tex)

## Overview

This manuscript presents a proposed counterexample to the conjecture of Carsten Thomassen, posed in *Girth in graphs* (Journal of Combinatorial Theory, Series B 35 (1983), 129–141): for every pair of positive integers $d,g$, every graph of sufficiently large average degree contains a subgraph of average degree at least $d$ and girth at least $g$.

## Main result

The manuscript establishes the following candidate theorem: there is an absolute integer $g_0$ such that, for every positive integer $D$, there exists a finite simple bipartite graph $G$ of average degree at least $D$ in which every nonempty subgraph $H$ of girth at least $g_0$ has average degree at most $60$.

Taking $d=61$ would disprove Thomassen's conjecture.

## Proof approach

The construction uses left and right multiplication in the finite group $\mathrm{SL}_2(\mathbb F_p)$, double cosets, and cyclic subgroups. Commuting left-right actions impose short-cycle constraints across degree layers, while spectral expansion controls edges on small vertex sets. The proof also uses probabilistic sampling, free products, and Bourgain–Gamburd expansion methods.

## Related work

- C. Thomassen, *Girth in graphs*, J. Combin. Theory Ser. B 35 (1983), 129–141.
- D. Kühn and D. Osthus, *Every graph of sufficiently large average degree contains a C4-free subgraph of large average degree*, Combinatorica 24 (2004), 155–162.
- O. Janzer and B. Sudakov, *Resolution of the Erdős–Sauer problem on regular subgraphs*, Forum of Mathematics, Pi 11 (2023), e19.
- Open Problem Garden: [Subgraph of large average degree and large girth (OPG-46708)](https://www.unsolvedmath.com/problems/OPG-46708).

## Keywords and related searches

Carsten Thomassen's conjecture (Thomassen conjecture); *Girth in graphs* (JCTB 1983); Open Problem Garden OPG-46708, *Subgraph of large average degree and large girth*; graphs of large average degree; arbitrarily large average degree; large minimum degree; high-girth subgraphs; subgraphs of large girth; high-girth subgraphs of high average degree; large average degree and large girth conjecture; bipartite graphs; average degree obstruction; bounded average degree of high-girth subgraphs; candidate counterexample; proposed disproof; d=61; absolute girth g_0; uniform average degree bound 60; short cycles; Kühn–Osthus theorem (Kuhn-Osthus); C4-free subgraphs of large average degree; Erdős–Sauer problem (Erdos-Sauer); Janzer–Sudakov regular subgraphs; SL2(Fp); finite groups; left and right multiplication; double cosets; cyclic subgroups; commuting actions; spectral expansion; expander graphs; Bourgain–Gamburd; free products; probabilistic sampling; structural graph theory; extremal combinatorics. This is a proposed construction awaiting independent verification.

## AI assistance

The proof was obtained by GPT-6.3.
