## 题面

**a)** 设 P 是 n 阶的实随机方阵。实数 1 是 P 的极小多项式的单根。（可利用习题 20。）此外，P 的极小多项式的每个模为 1 的根都是单根。

**b)** 设 A 是一个正实矩阵，它承认一个极端向量 $z \succ 0$ ，谱半径为 $\varrho$ 。A 的极小多项式的所有模为 $\varrho$ 的根都是单根。

在习题 25 至 30 中，我们考虑一个实弗雷歇空间 E 和 E 中的一个闭凸锥 C，并假设 C 的内部非空。由 C 诱导的 E 上的序关系记作 $\preccurlyeq_{\mathrm{C}}$ 。于是，对 E 中的 $x$ 、$y$ ，$x \succcurlyeq_{\mathrm{C}} y$ 当且仅当 $x - y \in \mathrm{C}$ 。我们将用 $x \succ_{\mathrm{C}} y$ 表示关系 $x - y \in \mathring{\mathrm{C}}$ 。

我们考虑满足下列条件的连续映射 u: E → E：

**(i)** 映射 u 是正齐次的：$u(\lambda x) = \lambda u(x)$ 对每个实数 $\lambda \geqslant 0$ 成立；

**(ii)** 映射 u 关于 C 是递增的，即 $x \succsim_{C} y$ 蕴含 $u(x) \succsim_{C} u(y)$ ；

**(iii)** 对每个 $x \in \mathrm{C} - \{0\}$ ，有 $u(x) \in \mathring{\mathrm{C}}$ 。

这些习题取自 P.-L. 利翁斯 2020/2021 学年在法兰西公学院的课程，其目标是在某些条件下证明：存在元素 $x \in \mathrm{C} - \{0\}$ 与 $\lambda > 0$ 使得 $x = \lambda u(x)$ ；特别地，这给出了克赖因–鲁特曼定理（III, p. 94, 定理 4 与 III, p. 97, 命题 8）的另一个证明。

对 $f \in \mathring{\mathrm{C}}$ 与 $\lambda \in \mathbf{R}_{+}$ ，我们把方程 $y = \lambda u(y) + f$ 的上解（相应地，下解）称为一个元素 $y \in \mathrm{C}$ ，它满足 $y \succcurlyeq_{\mathrm{C}} \lambda u(y) + f$ （相应地，满足 $y \preccurlyeq_{\mathrm{C}} \lambda u(y) + f$ ）。我们用 $U_{f}$ 表示由 $\lambda \in \mathbf{R}_{+}$ （使方程 $y = \lambda u(y) + f$ 的上解集合非空）所成的集。

## 解答

a) 随机矩阵的每个幂仍随机，故最大行和范数始终为 1。若模为 1 的某特征值有非平凡 Jordan 块，则该块对应的幂的矩阵元有随次数线性（或更高次）增长的项，与幂有界矛盾。故极小多项式的这些根都是单根，特别包括 1。

b) 对谱半径正的情形，用上一题的对角相似将 $A/\rho$ 化成随机矩阵，应用 a)。若谱半径为零，上一题给 $A=0$，极小多项式为 $X$。

---
