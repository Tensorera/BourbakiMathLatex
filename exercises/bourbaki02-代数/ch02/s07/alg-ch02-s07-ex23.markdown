## 题面

证明：为使线性映射 $u$ （由向量空间 $E$ 到向量空间 $F$ ）满足 $\mathrm{rg}(t u) = \mathrm{rg}(u)$ ，必要且充分条件是 $\mathrm{rg}(u)$ 有限（参见习题 3 (d)）。

## 解答

令 $U=\operatorname{Im}u$。$u$ 分为 $E\twoheadrightarrow U\hookrightarrow F$。对偶后，前一个满射诱导单射，后一个包含诱导形式限制 $F^*\twoheadrightarrow U^*$，它满射因为任一 $U$ 上的形式可以延到 $F$。因此
$$
\operatorname{rg}(u^{\mathrm t})=\dim U^*,\qquad \operatorname{rg}(u)=\dim U.
$$
若 $\dim U$ 有限，对偶同维。若 $\dim U=\kappa$ 无限，则习题 3(d) 作用于 $U^*\simeq K_d^I$ 的坐标积，给出 $\dim U^*=|K|^\kappa\ge 2^\kappa>\kappa$。故两秩相等恰好在有限维情形。

---
