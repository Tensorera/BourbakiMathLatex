## 题面

**第 2 题**

设 $k$ 为一个域，$m$ 为满足 $\geqslant 1$ 的整数，I 为多项式环 $k[\mathbf{T}_{1},\ldots,\mathbf{T}_{m}]$ 的一个理想，它由 $\mathbf{M}_{1},\ldots,\mathbf{M}_{s}$ 所表示的单项式生成，这些点属于 $\mathbf{R}_{+}^{m}$，即 $\mathbf{R}^{m}$ 的“正象限”。记 $\mathcal{N}$ 为 $\mathbf{R}_{+}^{m}$ 中的集合 $\mathbf{M}_{i}+\mathbf{R}_{+}^{m}$（$1\leqslant i\leqslant s$）之并的凸包。

**a)** 置 $m = (T_1, \ldots, T_m)$、$A = k[T_1, \ldots, T_m]_m$ 及 $q = I.A$。证明 $A/q$ 具有有限长度，当且仅当 $\mathbf{R}_+^m - \mathcal{N}$ 的体积有限。

**b)** 证明等式 $e_q(A) = m! \operatorname{Vol}(\mathbf{R}_+^m - \mathcal{N})$。

## 解答

写指数为 $\alpha\in\mathbf N^m$。一个单项式进入 $I$，当且仅当其指数逐坐标支配某个 $M_i$。

**a)** 有限长度等价于每条坐标轴上存在属于 $I$ 的单项式，即 $I$ 含各 $T_j$ 的一个幂。若有这些纯幂，则 $\mathbf R_+^m\setminus\mathcal N$ 包含于由这些轴截距界定的有界盒，体积有限。若某条第 $j$ 轴上没有纯幂，每个 $M_i$ 在其余坐标之和至少 $1$，因而凸包同样满足该不等式；补集包含 $\sum_{i\ne j}x_i<1$ 的无界正体积柱体，故体积无限。

**b)** 设 q 为定义理想。令 $E_n$ 为 $I^n$ 的指数集，则
$$
(n+s)\mathcal N\cap\mathbf N^m\ \subseteq E_n\
\subseteq n\mathcal N\cap\mathbf N^m .
$$
右边立即由乘积生成元得到。左边若 $\alpha\in(n+s)\mathcal N$，可写 $\alpha=\sum_i\lambda_i M_i+u$，$\lambda_i\ge0$、$\sum_i\lambda_i=n+s$、$u\ge0$。各 $\lambda_i$ 下取整的和至少 $n$，可从中取总数恰为 $n$ 的非负整数系数，其单项式被 $\alpha$ 支配。取两边补集的格点计数，$\ell(A/q^n)$ 恰为中间的计数，因为未落在 $I^n$ 的单项式给 Artin 商的一组 $k$-基。补多面体有界且边界测度零，故按格点 Riemann 和，两端除以 $n^m$ 都趋向所述体积。Hilbert–Samuel 最高项系数为 $e_q/m!$，得公式。若未满足 a)，通常此处的有限余长度重数并未定义。

---
