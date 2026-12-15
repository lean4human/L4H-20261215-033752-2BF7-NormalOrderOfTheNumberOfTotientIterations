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

## Source attribution

Authors: Paul Erdős

Location: Erdős and Graham (1980), Section 9, printed pages 80–81. Second question in the opening paragraph of page 81.

Erdős and Subbarao printed the almost-all convergence question in 1972. Erdős, Granville, Pomerance and Spiro obtained the normal order conditionally in 1990. Plasma AI gives an unconditional formal proof of the existence of the normal-order constant.

Previous manuscript commit: `74dc9422450dcc4e975db6aa2c7fd14765703bb6`

## 中文题名

欧拉函数迭代次数的正常阶

## 中文题面

对每个整数 $n\ge 2$，令 $f(n)$ 为反复施用欧拉函数直到达到一所需的次数。是否存在实常数 $\alpha$，使得对每个 $\varepsilon>0$，集合 $\{n\ge 2:|f(n)/\log n-\alpha|<\varepsilon\}$ 都具有自然密度一？

## 中文假设

令 $\varphi_1=\varphi$ 为欧拉函数，$\varphi_{k+1}=\varphi\circ\varphi_k$。迭代次数为 $f(n)=\min\{k\ge 1:\varphi_k(n)=1\}$。对数取自然对数。给 $0$ 和 $1$ 处的比值补定义不会改变自然密度。 若正整数 $N$ 趋于无穷时 $\#\{n\in A:n<N\}/N\to d$，则称集合 $A$ 的自然密度为 $d$。

## 中文来源说明

保罗·埃尔德什与罗纳德·格雷厄姆，《组合数论中的新旧问题与结果》（1980 年）。第 9 节，印本第 80–81 页，第 81 页开头一段的第二问。
