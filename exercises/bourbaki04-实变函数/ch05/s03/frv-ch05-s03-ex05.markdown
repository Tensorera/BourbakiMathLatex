## 题面

设 $f$ 是定义在 $+\infty$ 的某个邻域上的实凸函数，且满足 $f(x) \gg x$ 。称 $f$ 在 $+\infty$ 的某个邻域上是正则凸的，如果对每个凸函数 $g$ （定义在 $+\infty$ 的某个邻域上）且满足 $f \sim g$ ，也有 $f_d' \sim g_r'$ 。

对每个数 $\alpha > 0$ 与充分大的 x，设 $k(\alpha, x)$ 是诸数 $\left(f(y) - (y - x)f_{d}'(y)\right)/f(x)$ 的下确界（当 y 取遍 $\geqslant x$ 且满足 $f_{d}'(y) \leqslant (1 + \alpha)f_{d}'(x)$ 的数所成的集时）。类似地，设 $h(\alpha, x)$ 是诸数

$$
\left(f (z) + (x - z) f _ {d} ^ {\prime} (z)\right) / f (x)
$$

（当 $z$ 取遍 $\leqslant x$ 且满足 $f_d'(z) \geqslant (1 - \alpha)f_d'(x)$ 的数所成的集时）的下确界。设 $\psi(\alpha) = \limsup_{x \to +\infty} k(\alpha, x)$ ， $\varphi(\alpha) = \limsup_{x \to +\infty} h(\alpha, x)$ 。证明： $f$ 在

$+\infty$ 的某个邻域上正则凸的充分必要条件是，对一切充分小的 $\alpha$ 有 $\psi(\alpha) < 1$ 且 $\varphi(\alpha) < 1$ 。

## 解答

在充分大的尾区间上记 $p(x)=f'_+(x)>0$。它非减并趋于无穷，且凸函数可用 $p$ 的积分表示差分。定义两种切线亏量
$$
D_x^+(y)=\int_x^y(p(y)-p(t))dt,\qquad
D_x^-(z)=\int_z^x(p(t)-p(z))dt.
$$
它们就是题中相应比值以 $1$ 减去后乘 $f(x)$ 所得的量。

**充分性。** 固定足够小的 $\alpha>0$。由两个上极限严格小于 $1$，存在 $\delta>0$，对所有足够大的 $x$ 可分别取合格的 $y,z$，使两个亏量都至少为 $\delta f(x)$。由于亏量分别不超过 $\alpha p(x)(y-x)$、$\alpha p(x)(x-z)$，两个长度均至少为 $\delta f(x)/(\alpha p(x))$。此外 $z\to\infty$，因为 $p(z)\ge(1-\alpha)p(x)\to\infty$。对任一 $g\sim f$，其左导数夹在两条割线斜率之间：
$$
\frac{g(x)-g(z)}{x-z}\le g'_-(x)\le\frac{g(y)-g(x)}{y-x}.
$$
若 $|g-f|\le\varepsilon f$ 于三点处，上侧斜率不超过 $(1+\varepsilon)(1+\alpha)p(x)+2\varepsilon f(x)/(y-x)$，下侧斜率不小于 $(1-\alpha)p(x)-2\varepsilon f(x)/(x-z)$。先令 $\varepsilon$ 趋零，再令 $\alpha$ 趋零，得到 $g'_-(x)\sim p(x)$。

**必要性。** 设 $f$ 正则凸。取 $g=f$ 即得 $p(x)/f'_-(x)\to1$，故远处不可能有相对量固定的导数跃变。若 $k(\alpha,x_j)\to1$，写 $F=f(x_j)$、$p=p(x_j)$、$x=x_j$，沿此序列所有合格的右亏量均为 $o(F)$。令 $Y$ 为导数首次达到 $(1+\alpha/4)p$ 的位置。因相对跃变趋零，首次达到 $(1+\alpha/2)p$ 的位置 $y\ge Y$ 的右导数至多 $(1+\alpha)p$。于是 $D_x^+(y)\ge(\alpha/4)p(Y-x)$，从而 $Y-x=o(F/p)$。

取斜率 $s=(1+\alpha/4)p$ 的直线 $L_j$，使 $L_j(x)=(1+\eta_j)F$，其中 $\eta_j>0$ 趋零。在 $[x,Y]$ 上它高于 $f$ 的量至多 $\eta_jF+(s-p)(Y-x)=o(F)$；在 $Y$ 之后超出量只减，且 $f\ge F$。对 $t\le x$，由斜率 $p$ 的支撑线，$L_j(t)>f(t)$ 只可能在距 $x$ 至多 $\eta_j F/(s-p)=o(F/p)$ 的区间上；在此 $f(t)\ge F-o(F)$。所以 $L_j\le(1+o(1))f$ 在固定尾区间上一致成立，且可能高于 $f$ 的部分向右逃逸，因为 $F/p=O(x)$（由凸函数的割线下界）。

若 $h(\alpha,x_j)\to1$，令 $Y$ 为导数首次达到 $(1-\alpha/4)p$ 的位置。首次达到 $(1-\alpha/2)p$ 的位置 $z\le Y$，其右导数介于 $(1-\alpha)p$ 与 $(1-3\alpha/8)p$ 之间（取充分大的 $j$，用相对跃变趋零）。故 $D_x^-(z)\ge(\alpha/8)p(x-Y)$，即 $x-Y=o(F/p)$。这次取 $s=(1-\alpha/8)p$，仍令 $L_j(x)=(1+\eta_j)F$。在 $[Y,x]$ 的超出量至多 $\eta_j F+(p-s)(x-Y)=o(F)$。在 $Y$ 左侧，由 $p(t)\le(1-\alpha/4)p<s$，超出量向左至少以速率 $\alpha p/8$ 减小，故有超出仅在距 $x$ 为 $o(F/p)$ 的范围内，那里 $f(t)\ge F-o(F)$。向右由支撑线估计超出量至多 $\eta_j F$。所以也得到与右侧同样的一致相对控制和向右逃逸。

在任一情形，抽取子列使每条线在以前各接触点的邻域低于 $f$，且以前各线在新接触点邻域低于 $f$。前者由可能超出区域向右逃逸，后者由 $f(t)/t\to\infty$。令 $g=\max(f,\sup_j L_j)$，所得局部有限的上包络凸且 $g\sim f$，因为任何有限组直线最终低于 $f$，余线的相对超出量一致趋零。而在 $x_j$ 的邻域只有 $L_j$ 高于 $f$，故 $g'_-(x_j)=s_j$，其比值 $s_j/p(x_j)$ 是固定的非一常数。这与正则凸矛盾。两个上极限至多为 $1$，所以均严格小于 $1$。

---
