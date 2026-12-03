## 题面

¶ \*若 G 是一个阶为 n 的有限群，则 G 的自同构个数为 $\leqslant n^{\log n/\log 2}$ （证明存在 G 的一个生成集 $\{a_{1}, a_{2}, \ldots, a_{m}\}$ ，使得 $a_{i}$ 不属于由 $a_{1}, a_{2}, \ldots, a_{i-1}$ 生成的子群（对 $2 \leqslant i \leqslant m$ ）；由此推出 $2^{m} \leqslant n$ ，且 G 的自同构个数为 $\leqslant n^{m})\cdot*$

## 解答

从 $G_0=\{e\}$ 出发，只要 $G_{i-1}\ne G$，就选取 $a_i\in G\setminus G_{i-1}$，并令 $G_i=\langle G_{i-1},a_i\rangle$。每一步都是严格的子群扩张，所以 $[G_i:G_{i-1}]\geqslant2$。由 $G$ 的有限性，过程在某个 $m$ 处给出 $G_m=G$，并且 $n\geqslant2^m$。每个自同构由生成元 $a_1,\ldots,a_m$ 的像唯一确定，故至多有 $n^m\leqslant n^{\log n/\log2}$ 个。当 $n=1$ 时，取空生成集，唯一自同构是恒等映射。

---
