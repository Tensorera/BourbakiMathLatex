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

---
