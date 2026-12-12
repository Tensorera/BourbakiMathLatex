## 题面

¶ 设 (G, X, Y) 为逆紧对应（习题 10）。

a) 证明：若 $\mathfrak{B}$ 是 $X$ 上由闭集组成的滤子基，则

$$
\bigcap_ {\mathbf {M} \in \mathfrak {B}} \mathrm{G} (\mathbf {M}) = \mathrm{G} \left(\bigcap_ {\mathbf {M} \in \mathfrak {B}} \mathbf {M}\right).
$$

b) 对每个 $y \in \mathbf{Y}$ 及每个邻域 $\mathbf{V}$（$\overline{\mathbf{G}}(y)$ 在 $\mathbf{X}$ 中的），证明存在一个邻域 $\mathbf{W}$（$y$ 在 $\mathbf{Y}$ 中的），使得 $\overline{\mathbf{G}}^{1}(\mathbf{W}) \subset \mathbf{V}$（“根作为参数的函数的连续性”）（利用 § 9 习题 6）。

## 解答

**(a)** 右方显然含于左方。若 $y$ 属于左方，每个 $M\in\mathfrak B$ 皆与纤维 $G^{-1}(y)$ 相交；这些交在该纤维内闭且有有限交性质。纤维与图的第二投影之纤维同胚，故拟紧，给所有交的公共点，证明反包含。

**(b)** 可将 $V$ 缩为纤维的开邻域。由 (a) 上一题所用的闭性，$G(X\setminus V)$ 闭且不含 $y$；取 $W$ 为其补集，就有 $G^{-1}(W)\subset V$。

---
