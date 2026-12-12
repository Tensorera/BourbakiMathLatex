## 题面

**第 2 题**

令 $f: \mathbf{Z} \to \mathbf{Z}$ 为映射。证明以下三个性质等价：

**a)** 存在 $n_0, n_1$ 属于 $\mathbf{Z}$ 以及 $\mathrm{P}$ 属于 $\mathbf{Q}[\mathrm{T}]$，使得 $f(n) = 0$ 当 $n \leqslant n_1$，且 $f(n) = \mathrm{P}(n)$ 当 $n \geqslant n_0$。

**b)** 存在一个有限支撑族 $(a_i)_{i\in \mathbf{Z}}$，其元素属于 $\mathbf{Z}$，使得 $f(n) = \sum_{i\in \mathbf{Z}}a_i\left[ \begin{array}{cc}n + i\\ i \end{array} \right]$ 对每个 $n\in \mathbf{Z}$ 都成立。

**c)** 存在 $r \in \mathbf{Z}$ 和 $Q \in \mathbf{Z}[T, T^{-1}]$，使得 $\sum_{n \in \mathbf{Z}} f(n) T^n = (1 - T)^r Q(T)$。

于是称 $f$ 在无穷远处为多项式。

推广到从 Z 到任意 Z-模的映射情形。

## 解答

按本节规定，方括号在下指标为负或大于上指标时取零。因此 b) 按所写无法与 a) 等价：每个这样的函数当 $n<0$ 时都为零，但 $f(-1)=1$、其余为零满足 a)、c)。即使限制支撑于非负次数，$f=\mathbf1_{\{1\}}$ 也不是这些未平移基函数的有限组合：对非负 $n$，每个非零基函数都是一个多项式，故组合若最终为零就处处为零。

正确的 b) 可以取「存在固定 $s\ge1$ 及有限支撑整数族 $(a_j)$，使
$f(n)=\sum_j a_j\left[\begin{smallmatrix}n-j+s-1\\s-1\end{smallmatrix}\right]$」。其生成函数恰为 $(1-T)^{-s}\sum_j a_jT^j$，所以与 c) 等价（必要时可把 $s$ 增加）。这一展开也直接推出 a)，因为每项在 $n$ 足够大时是一个有理系数多项式，而在足够小时全为零。反之，设 $f$ 的终端多项式次数小于 $s$。把级数乘以 $(1-T)^s$ 取 $s$ 阶后向差分；它在足够大的 $n$ 消失，而在足够小的 $n$ 仍为零。因此所得为整系数 Laurent 多项式，给 c)。

值域若是任意 $\mathbf Z$-模 $G$，使用相同的差分证明。相应的「终端多项式」可定义为 $s$ 阶差分最终消失，等价于终端是 $\sum_{j=0}^{s-1}\binom{n-n_0}{j}g_j$（$g_j\in G$），由有限差分的 Newton 公式；生成级数则是 $(1-T)^{-s}Q$，其中 $Q$ 是 $G$ 系数的 Laurent 多项式。

---
