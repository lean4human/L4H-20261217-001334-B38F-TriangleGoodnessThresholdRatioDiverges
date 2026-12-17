# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Does the edge threshold for triangle goodness grow faster than linearly?

## Original statement

    Does $F(n)/n$ tend to $+\infty$ as $n\to\infty$? Equivalently, for every real $C$ is there an integer $N$ such that $F(n)/n>C$ for every integer $n\ge N$ with $n\ge2$?

## Source or original work

    S. A. Burr, P. Erdős, R. J. Faudree, C. C. Rousseau and R. H. Schelp. An extremal problem in generalized Ramsey theory. Ars Combinatoria 10 (1980), 193–203. Section 5, ‘Question’, printed page 202, final sentence.

## Definitions and assumptions

    A connected simple graph $G$ on $n$ vertices is triangle-good if $R(K_3,G)=2n-1$. The Ramsey number $R(K_3,G)$ is the least order of a complete graph whose every red-blue edge coloring contains a red triangle or a blue copy of $G$ as a subgraph. For each $n\ge2$, let $F(n)$ be the largest integer $q$ in $0\le q\le\binom{n}{2}$ such that every connected simple graph on $n$ vertices with at most $q$ edges is triangle-good. The existential maximum $f(n)$ is the largest edge count attained by a single connected triangle-good graph of order $n$.
