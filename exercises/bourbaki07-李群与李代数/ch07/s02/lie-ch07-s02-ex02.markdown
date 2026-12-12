## 题面

**第 2 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 $e$ 是元素 $\begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ ，它属于 $\mathfrak{sl}(2, \mathbf{C})$ 。证明 $\mathbf{C}e$ 是 $\mathfrak{sl}(2, \mathbf{C})$ 的极大幂零李子代数，但不是 $\mathfrak{sl}(2, \mathbf{C})$ 的嘉当子代数。

## 解答

在 $\mathfrak{sl}_2(\mathbb C)$ 中，$e$ 的中心化子是 $\mathbb Ce$，由直接计算可见。任何包含它的二维幂零李子代数必交换（二维非交换代数的下中心列不会归零），所以不存在。整个 $\mathfrak{sl}_2$ 也非幂零，故 $\mathbb Ce$ 极大幂零。但 $h=\operatorname{diag}(1,-1)$ 满足 $[h,e]=2e$，在该直线的正规化子中且不在直线上，所以它不是 Cartan 子代数。

---
