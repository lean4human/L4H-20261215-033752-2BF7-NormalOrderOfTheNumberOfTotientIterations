# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Normal order of the number of totient iterations

## Original statement

    For each integer $n\ge 2$, let $f(n)$ be the number of iterations of Euler's totient function needed to reach one. Is there a real constant $\alpha$ such that for every $\varepsilon>0$ the set $\{n\ge 2:|f(n)/\log n-\alpha|<\varepsilon\}$ has natural density one?

## Source or original work

    Paul Erdős and Ronald L. Graham, Old and New Problems and Results in Combinatorial Number Theory (1980). Section 9, printed pages 80–81. Second question in the opening paragraph of page 81.

## Definitions and assumptions

    Write $\varphi_1=\varphi$ for Euler's totient function and $\varphi_{k+1}=\varphi\circ\varphi_k$. The iteration count is $f(n)=\min\{k\ge 1:\varphi_k(n)=1\}$. The logarithm is natural. Assigning values to the ratio at $0$ and $1$ leaves all natural densities unchanged. A set $A$ has natural density $d$ if $\#\{n\in A:n<N\}/N\to d$ as the positive integer $N$ tends to infinity.
