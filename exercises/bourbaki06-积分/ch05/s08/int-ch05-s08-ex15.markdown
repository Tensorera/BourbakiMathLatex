## 题面

设 $(\mathrm{T}_{\iota})_{\iota \in I}$ 为任意一族紧空间，且对每个 $\iota \in I$，设 $\mu_{\iota}$ 为 $\mathrm{T}_{\iota}$ 上总质量为 1 的正测度；设 $\mu$ 为乘积测度 $\bigotimes_{\iota \in I} \mu_{\iota}$（在 $\mathrm{T} = \prod_{\iota \in \mathrm{I}}\mathrm{T}_{\iota}$ 上）。对把 I 分成两个子集的每个分割 (L, M)，把 T 与

乘积 $\mathrm{T_L} \times \mathrm{T_M}$ 等同，其中 $\mathrm{T_L} = \prod_{\iota \in \mathrm{L}} \mathrm{T}_{\iota}$；对每个 $t \in \mathrm{T}$，记 $t_{\mathrm{L}} = \mathrm{pr}_{\mathrm{L}} t$，使得

$t$ 与 $(t_{\mathrm{L}}, t_{\mathrm{M}})$ 等同；设 $\mu_{\mathrm{L}}$ 为测度 $\bigotimes_{\iota \in \mathrm{L}} \mu_{\iota}$（在 $\mathrm{T}_{\mathrm{L}}$ 上）。设 $p$ 为有限

实数 $\geqslant 1$；对每个函数 $\mathbf{f}$（属于 $\mathcal{L}_{\mathrm{F}}^{p}(\mathrm{T},\mu)$；F 为 Banach 空间或 $\mathrm{F} = \overline{\mathbf{R}}$），记 $\mathbf{f}_{\mathrm{L}}(t) = \int \mathbf{f}(t_{\mathrm{L}},t_{\mathrm{M}}) d\mu_{\mathrm{M}}(t_{\mathrm{M}})$。证明：关于 I 的有限子集 L 所成的有向集，$\mathbf{f}_{\mathrm{L}}$ $p$ 阶平均收敛于 $\mathbf{f}$，而 $\mathbf{f}_{\mathrm{M}}$ $p$ 阶平均收敛于等于 $\int \mathbf{f} d\mu$ 的常值函数。（用一个只依赖有限个变量的连续函数逼近 $\mathbf{f}$。）

由此推出：若 $\mu$ -可测子集 $A$（含于 $T$）满足：对一切 $t \in A$，每个点 $t' \in T$（其坐标除有限个指标外都与 $t$ 的坐标相等）也属于 $A$，则 $\mu(A) = 0$ 或 $\mu(A) = 1$。

## 解答

令 $P_Lf$ 为对补集坐标积分所得的 $f_L$，截面上不定处任选版本。由 Fubini 和凸函数 $\|\,\cdot\,\|^p$ 的 Jensen 不等式，$\|P_Lf\|_p\le\|f\|_p$，且对 $P_M$ 同样成立。依赖有限坐标的连续函数在 $L^p$ 稠密：先用紧空间上的连续函数逼近，可处理 Banach 值的有限简单函数；再以 Stone–Weierstrass 定理逼近各连续标量系数，有限坐标代数含常数且分离点。

给定这样的 $g$，若 $L$ 已包含 $g$ 所依赖的有限坐标，便有 $P_Lg=g$，$P_Mg=\int g\,d\mu$。于是
\[
\|P_Lf-f\|_p\le2\|f-g\|_p,\qquad
\|P_Mf-\textstyle\int f\,d\mu\|_p\le2\|f-g\|_p.
\]
右端可任意小，证明两项有向收敛。

若 $A$ 如题，则其指示函数对任意有限 $L$，在固定 $M$ 坐标的纤维上恒为常数，因为纤维内只改动有限个坐标。故 $P_M\mathbf1_A=\mathbf1_A$ 几乎处处。第二个收敛结论说明 $\mathbf1_A=\mu(A)$ 几乎处处，故 $\mu(A)\in\{0,1\}$。

---
