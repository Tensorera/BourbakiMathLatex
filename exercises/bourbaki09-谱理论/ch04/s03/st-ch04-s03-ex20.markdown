## 题面

设 $n \in \mathbf{N}$ 。我们用 $V_n$ 表示 $\mathbf{C}$ 的由复数 $\lambda$ （它们满足 $\mathcal{R}(\lambda) > -n - 1$ 且 $\lambda \notin \{-1, -2, \ldots, -n\}$ ）组成的开集。

设 $\lambda\in V_{0}$ 。我们用 $x_{+}^{\lambda}$ 表示 $\mathbf{R}$ 上的由局部可积函数

$$
x \mapsto \left\{ \begin{array}{l l} 0 & \text { if } x \leqslant 0, \\ x ^ {\lambda} & \text { if } x > 0. \end{array} \right.
$$

**a)** 映射 $\lambda \mapsto x_{+}^{\lambda}$ （从 $\mathrm{V}_0$ 到 $\mathcal{D}'(\mathbf{R})$ 中的）是解析的。

**b)** 设 $n \in \mathbf{N}$ 。对每个 $\lambda \in V_n$ ，在 $\mathcal{D}(\mathbf{R})$ 上由

$$
\begin{array}{l} \varphi \mapsto \int_ {0} ^ {1} x ^ {\lambda} \Big (\varphi (x) - \varphi (0) - x \varphi^ {\prime} (0) - \dots - \frac {x ^ {n - 1}}{(n - 1) !} \varphi^ {(n - 1)} (0) \Big) d x \\ \qquad + \int_ {1} ^ {+ \infty} x ^ {\lambda} \varphi (x) d x + \sum_ {k = 1} ^ {n} \frac {\varphi^ {(k - 1)} (0)}{(k - 1) ! (\lambda + k)} \end{array}
$$

定义的映射是缓增广义函数；它不依赖于使 $\lambda \in V_{n}$ 的整数 n，并且与 $x_{+}^{\lambda}$ 一致当 $\lambda \in V_{0}$ 时。

我们将用 $x_{+}^{\lambda}$ 表示这样定义的广义函数，对每个 $\lambda$ 属于诸集 $V_{n}$ （$n \in N$ ）之并。

**c)** 设 $n \in N$ ，$\lambda \in C$ 满足 $-n - 1 < \mathcal{R}(\lambda) < -n$。对 R 上每个施瓦茨函数 $\varphi$ ，我们有

$$
\langle x _ {+} ^ {\lambda}, \varphi \rangle = \int_ {0} ^ {+ \infty} x ^ {\lambda} \left(\varphi (x) - \varphi (0) - x \varphi^ {\prime} (0) - \dots - \frac {x ^ {n - 1}}{(n - 1) !} \varphi^ {(n - 1)} (0)\right) d x.
$$

从 $V_{n}$ 到 $\mathcal{D}'(\mathrm{U})$ 中的由 $\lambda\mapsto x_{+}^{\lambda}$ 定义的映射是解析的。

$d)$ 对每个 $\lambda$ （属于诸集 $V_{m}$ 之并的），我们有公式

$$
(x _ {+} ^ {\lambda}) ^ {\prime} = \lambda x _ {+} ^ {\lambda - 1}.
$$

## 解答

记 $P_{n-1}\varphi(x)=\sum_{j=0}^{n-1}\varphi^{(j)}(0)x^j/j!$，当 $n=0$ 时为空和。

**(a, b)** 在零点附近，Taylor 余项满足
$$
|\varphi(x)-P_{n-1}\varphi(x)|\le C x^n \max_{0\le y\le1}|\varphi^{(n)}(y)|,\qquad 0<x\le1 .
$$
首积分因 $\operatorname{Re}\lambda>-n-1$ 而绝对收敛；无穷远端由适当的 Schwartz 半范数控制，余下有限项为连续的点导数泛函。因此公式定义了缓增分布。若将 $n$ 增加一，首积分的变化等于 $-\varphi^{(n)}(0)/(n!(\lambda+n+1))$，恰与末和式中新的一项抵消。对 $n=0$，公式就是原来局部可积函数的配对，故扩张相容。

各积分关于 $\lambda$ 可在被积式上取任意次导数：只需乘 $(\log x)^r$。在 $V_n$ 的任意紧子集上，这些导数都有统一的可积控制（靠近零点有正的幂次余量）。这些控制也对 Schwartz 空间每个有界测试族一致，由差商或局部幂级数可知所得映射在强分布拓扑中全纯。取 $n=0$ 特别给出 (a)。

**(c)** 当 $-n-1<\operatorname{Re}\lambda<-n$ 时，$\int_1^\infty x^{\lambda+j}\,dx=-(\lambda+j+1)^{-1}$ 对 $0\le j<n$ 成立。因此可把末和式并入从 $1$ 到无穷远的积分，所得正是整区间扣除 Taylor 多项式的表达。全纯性如上，值域为 $\mathcal D'(\mathbb R)$。

**(d)** 先在 $\operatorname{Re}\lambda>0$ 处分部积分，零点边界项为零，得 $(x_+^\lambda)'=\lambda x_+^{\lambda-1}$。以恒等定理将等式延拓到两边均定义的各非极点。原题包括 $\lambda=0$，此时 $x_+^{-1}$ 无直接定义，右端应取其可去奇点的极限。由 (b) 中的 $\varphi(0)/\lambda$ 项，该极限为 $\delta_0$，也正是阶跃函数 $x_+^0$ 的分布导数。

---
