## 题面

设 $f$ 是数值函数 $\geqslant 0$，定义在空间 $\mathbf{R}_+^* = ]0, +\infty[$ 中，且关于 Lebesgue 测度 $p$ 次可积 $(1 < p < +\infty)$。令 $F(x) = \int_0^x f(t) dt$（对一切 $x > 0$）。

**a)** 证明当 $x$ 趋于 0 或 $+\infty$ 时，$F(x) = o(x^{(p - 1) / p})$（利用 Hölder 不等式）。

**b)** 证明函数 $\mathrm{F}(x)/x$ 在 $R_{+}^{*}$ 中 p 次可积，且

$$
\int_ {0} ^ {+ \infty} \left(\frac {\mathrm{F} (x)}{x}\right) ^ {p} d x \leqslant \left(\frac {p}{p - 1}\right) ^ {p} \int_ {0} ^ {+ \infty} (f (x)) ^ {p} d x
$$

（Hardy 不等式。）（先考虑 $f \in \mathcal{K}(\mathbf{R}_+^*)$ 的情形；对每个紧区间 $[a, b] \subset \mathbf{R}_+^*$，给出积分

$$
\int_ {a} ^ {b} \left(\frac {\mathrm{F} (t)}{t}\right) ^ {p} d t
$$

的上界估计，方法是用分部积分并利用 Hölder 不等式。）

## 解答

---
