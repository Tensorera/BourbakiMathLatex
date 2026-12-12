## 题面

设 A 是 R 上向量空间 E 的非空子集，p 是 E 上的一个次线性函数。假设对 A 的每一对点 x、y，存在 $z \in A$ 使 $p(z - (x + y)) \leqslant 0$，且 $p(x) \geqslant 0$ 对所有 $x \in A$ 成立。证明：存在 E 上的线性型 h，使 $h(x) \leqslant p(x)$ 在 E 中成立，且 $h(x) \geqslant 0$ 对 $x \in A$ 成立。（对诸 $\frac{1}{n}A$（n（整数）$\geqslant 1$）之并应用习题 4, c)。）

## 解答

设 $A'=\bigcup_{n\ge1}n^{-1}A$。由假设可归纳得：给定 $x_1,\ldots,x_k\in A$，有 $z\in A$ 使 $p(z-\sum_i x_i)\le0$。归纳时先近似前 $k-1$ 项之和，再把所得一点与 $x_k$ 相加并利用次加性。

取 $x/m,y/n\in A'$，应用此结论于 $n$ 个 $x$ 与 $m$ 个 $y$，得 $z\in A$、$p(z-nx-my)\le0$。正齐次性给出
$$
p\bigl(z/(2mn)-(x/m+y/n)/2\bigr)\le0.
$$
所以 $A'$ 满足第 4 题 c) 的假设，且 $\inf_{A'}p=0$，因为 $p$ 非负而对任一 $x\in A$ 有 $p(x/n)=p(x)/n\to0$。第 4 题 d) 给出 $h\le p$ 且 $\inf_{A'}h=0$，尤其 $h\ge0$ 于 $A$。

---
