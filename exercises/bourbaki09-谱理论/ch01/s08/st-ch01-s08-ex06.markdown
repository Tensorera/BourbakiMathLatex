## 题面

下面所有的 Banach 空间与所有的 Banach 代数都是复的。

设 $\Delta$ 为由 $|\zeta| \leqslant 1$ 给出的 $\mathbf{C}$ 中的圆盘，A 为在 $\Delta$ 上连续且在 $\Delta$ 的内部解析的复值函数所成的 Banach 代数（I，第 20 页，例 9）。

**a)** 若 $x \in A$，则 $x$ 在 A 中是下列函数的极限：

$$
\zeta \mapsto x _ {n} (\zeta) = x \left(\frac {n \zeta}{n + 1}\right).
$$

$\Delta$ 的恒等映射是 A 的一个生成元。

**b)** 空间 X(A) 典范地等同于 $\Delta$。（利用 I，第 142 页，命题 1 的断言 g）。）

**c)** 设 S 为 $\Delta$ 的一个闭子集，并把它等同于 $\mathsf{X}(\mathsf{A})$ 的一个闭子集。若 S 有一个非孤立点 $\zeta$，满足 $|\zeta| < 1$，则 S 对 Jacobson 拓扑的闭包是 $\Delta$。

$d)$ 对 $x \in \mathrm{A}$，设 $x^{*}(\zeta) = x(\overline{\zeta})$。则 $x \mapsto x^{*}$ 是 A 的一个等距对合。A 的 Hermite 特征标由 $\Delta$ 的实元素给出。

**e)** 映射 $x \mapsto x|U$ 是从 A 到 $\mathrm{P}(\mathbf{U})$ 上的一个同构。$\mathcal{C}_{\mathbf{R}}(\mathbf{U})$ 中的每个函数都是 $\mathrm{P}(\mathbf{U})$ 中函数的实部的一致极限。

## 解答

设 $\mathbf U$ 为单位圆，$P(\mathbf U)$ 为多项式的限制在一致范数下的闭包。

**a)** $x$ 在闭盘一致连续，所以径向缩放 $x_n$ 一致趋于 $x$。每个 $x_n$ 都在半径严格大于 $1$ 的圆盘内全纯，故其 Taylor 多项式在闭单位盘上一致逼近。于是多项式在 $A$ 稠密，坐标生成 $A$。

**b)** 任一特征 $\chi$ 在坐标 $z$ 上的值模至多 $\|z\|=1$，而由 a) 特征由这个值决定。每个闭盘点评价都是特征，故得双射。弱星拓扑与盘拓扑相合，因为全体 $A$ 函数连续且坐标给出反映射。

**c)** 若 $f\in A$ 在 $S$ 上为零，题给聚点与恒等定理使 $f$ 在开盘内全零，继而由连续性在闭盘全零。所以 $S$ 的理想零化子为零，其 Jacobson 闭包 $V(0)$ 恰为全闭盘。

**d)** 对合应读为 $x^*(\zeta)=\overline{x(\bar\zeta)}$；仅复合坐标共轭会把一般全纯函数变为反全纯。正确式通过共轭 Taylor 系数保持全纯，且等距并确为对合。评价 $\chi_\zeta$ 厄米当且仅当 $x(\bar\zeta)=x(\zeta)$ 对所有 $x\in A$ 成立；取坐标即要求 $\zeta$ 实，而实点确实满足。

**e)** 最大模原理使限制到 $\mathbf U$ 为等距。a) 及目标的闭包定义说明其像恰为 $P(\mathbf U)$。任一实三角多项式可写成
$$
a_0+\sum_{k=1}^N(a_k z^k+\bar a_k z^{-k})
=\operatorname{Re}(a_0+2\sum_{k=1}^N a_k z^k),
\qquad a_0\in\mathbb R.
$$
实三角多项式在实连续函数中一致稠密，故最后的逼近成立。

---
