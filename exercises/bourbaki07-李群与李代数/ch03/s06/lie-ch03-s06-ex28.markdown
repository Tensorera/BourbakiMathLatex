## 题面

**第 28 题**

举出一个有限维实李群 G 以及 G 的两个积分子群 A, B 的例子, 使得 $\mathrm{L}(\mathrm{G})=\mathrm{L}(\mathrm{A})+\mathrm{L}(\mathrm{B})$, 但 AB 不是 G 的子群 (参见《积分论》第 VII 章 § 3 第 3 号命题 6).

## 解答

取 $G=\mathrm{SL}(2,\mathbb R)$。令 $A$ 为对角线正的上三角子群，令 $B$ 为下单位三角子群。两者均是相应子代数的连通积分子群，而上三角迹零矩阵与严格下三角矩阵张成 $\mathfrak{sl}_2(\mathbb R)$。直接相乘或逆向作三角分解可知，$AB$ 恰是右下角大于零的矩阵。矩阵
$$
\begin{pmatrix}1&0\\1&1\end{pmatrix}\in B,\qquad
\begin{pmatrix}1&-2\\0&1\end{pmatrix}\in A
$$
均在 $AB$ 中，但按此顺序相乘的右下角为 $-1$，故不在 $AB$，说明它不是子群。

---
