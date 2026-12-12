## 题面

**第 4 题**

在下列习题中，假设 §5 的假设和记号成立。F 表示自由群 $\mathrm{F}(\mathbf{X})$，g 表示从 F 到 Magnus 群 $\Gamma(\mathbf{X})$ 的唯一同态，满足 $g(x)=1+x$ 对所有 $x\in X$ 成立（参见~定理 1）。

对所有 $n \in \mathbf{N}$，令 $\binom{\mathrm{T}}{n}$ 表示多项式

$$
\mathrm{T} (\mathrm{T} - 1) \dots (\mathrm{T} - n + 1) / n!.
$$

若 $f(\mathrm{T})$ 是多项式，令 $\Delta f$ 表示多项式 $f(\mathrm{T} + 1) - f(\mathrm{T})$。

于是 $\Delta\binom{\mathrm{T}}{0} = \Delta 1 = 0$，并且 $\Delta\binom{\mathrm{T}}{n} = \binom{\mathrm{T}}{n - 1}$ 在 $n \geqslant 1$ 时成立。

**(a)** 令 $f \in \mathbf{Q}[\mathrm{T}]$。证明以下性质等价：

**(b)** $f$ 将 $\mathbf{Z}$ 映入自身。

**(ii)** $f$ 是系数属于 $\mathbf{Z}$ 的各个 $\binom{\mathrm{T}}{n}$ 的线性组合。

**(iii)** $f(0)\in \mathbf{Z}$，且 $\Delta f$ 将 $\mathbf{Z}$ 映入自身。

（对 $\deg(f)$ 归纳，并注意 $\deg(\Delta f) = \deg(f) - 1$ 在 $\deg(f) \neq 0$ 时成立。）

满足上述性质的多项式 $f$ 称为二项式多项式。两个二项式多项式的和、积和复合仍是二项式多项式。

**(b)** 令 $p$ 是素数，并令 $f$ 是二项式多项式。证明 $f$ 将环 $\mathbf{Z}_p$（$p$-进整数环）映入自身（利用 $f$ 的连续性以及 $\mathbf{Z}$ 在 $\mathbf{Z}_p$ 中稠密这一事实）。

**(c)** 令 $\mathbf{P}$ 是素数集合，$\mathrm{S}_P$ 是 P-整数的集合（§4，习题 14），令 $\mathbf{Z}_P = \mathrm{S}_{\mathrm{P}}^{-1}\mathbf{Z}$。证明若 $f$ 是二项式多项式，则 $f$ 将 $\mathbf{Z}_{\mathrm{P}}$ 映入自身（将 (b) 应用于 $p$ 不属于 $\mathbf{P}$ 的素数）。

## 解答

**(a)** $\binom Tn$ 对所有整数取整数值：非负整数用通常组合数，负整数用 $\binom{-m}{n}=(-1)^n\binom{m+n-1}{n}$。故整数线性组合都有此性质。有整数值则 $f(0)$ 及逐点差分显然都取整数。反过来，对次数归纳：若 $\Delta f=\sum_j a_j\binom Tj$，其中 $a_j\in\mathbb Z$，则令 $P=\sum_j a_j\binom T{j+1}$，有 $\Delta P=\Delta f$ 且 $P(0)=0$。因此 $f-P$ 是常数 $f(0)$（非恒定有理多项式的差分降一次而不消失），得所求整数展开。常数的情形是归纳起点。和、积、复合保持整数值，因而仍为二项式多项式。

**(b)** 将有理系数视为 $\mathbb Q_p$ 的元素，多项式在 $\mathbb Q_p$ 上连续。因 $\mathbb Z$ 在 $\mathbb Z_p$ 中稠密、$\mathbb Z_p$ 在 $\mathbb Q_p$ 中闭，整数点的像在 $\mathbb Z_p$ 意味着所有 $\mathbb Z_p$ 点的像也在其中。

**(c)** 一个有理数属于 $\mathbb Z_P$ 当且仅当它对所有 $p\notin P$ 是 $p$ 进整数，因为其既约分母只能有 $P$ 中素因子。对各这样的 $p$ 应用 (b)，即得结论。

---
