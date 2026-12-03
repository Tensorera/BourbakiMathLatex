## 题面

a) 设 G 是一个群，M 是一个 G-模，且 g 是 G 的中心中的一个元素，使得 M 的自同态 $m \mapsto gm - m$ 是双射的。证明群 $\mathrm{H}^{p}(\mathrm{G}, \mathrm{M})$ 和 $\mathrm{H}_{p}(\mathrm{G}, \mathrm{M})$ 对 $p \geqslant 1$ 为零。 b) 设 V 是域 k 上的向量空间，且 Card(k) $\geqslant 3$ 。证明群 $\mathrm{H}^{p}(\mathrm{GL}(\mathrm{V}), \mathrm{V})$ 和 $\mathrm{H}_{p}(\mathrm{GL}(\mathrm{V}), \mathrm{V})$ 对 $p \geqslant 1$ 为零。

## 解答

**(a)** 设 $A=\mathbb Z[G]$。在平凡左 $A$-模的投射分解上，中心元 $g$ 的乘法是一个提升 $1_{\mathbb Z}$ 的链映射，故由分解的比较唯一性，它与恒等同伦。在 Hom 复形上预合成此映射等于在系数 $M$ 上乘以 $g$。在计算同调的平凡右模分解上，右乘 $g$ 同样与恒等同伦，且通过张量均衡也等于在系数上乘以 $g$。故 $g-1$ 在两种同调均诱导零映射。它在 $M$ 上为 $A$-线性同构，于是所诱导的零映射同时是同构，故各群为零。

**(b)** 取 $\lambda\in k\setminus\{0,1\}$。$\lambda\,1_V$ 在 $\operatorname{GL}(V)$ 的中心，且 $\lambda\,1_V-1_V=(\lambda-1)1_V$ 可逆，将 (a) 应用于自然系数模 $V$ 即得结论。

---
