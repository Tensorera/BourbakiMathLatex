## 题面

a) 借助斯特林公式证明：函数 $f_{n}(x) = \left|e^{-2x} - e^{-x}\sum_{k=0}^{n}(-1)^{k}\frac{x^{k}}{k!}\right|$ 在区间 $[0, +\infty[$ 上的最大值随 $1/n$ 趋于 0。

b) 由 a) 出发对整数 p 作归纳推出：对每个 $\varepsilon > 0$ 存在一个多项式 $g(x)$ ，使 $\left|e^{-px} - e^{-x}g(x)\right| \leqslant \varepsilon$ 对每个 $x \geqslant 0$ 成立（在 a) 中把 x 换成 px/2，并对 $e^{-(p-1)x/2}$ 应用归纳假设）。

## 解答

**a)** 令 $m=n+1$。由 Taylor 余项，
$$
f_n(x)\le e^{-x}\frac{x^m}{m!}
\le \frac{e^{-m}m^m}{m!}\sim (2\pi m)^{-1/2}.
$$
因此上确界趋零。$f_n$ 连续、在无穷远趋零，所以上确界确可取到。

**b)** 在 $[0,\infty)$ 的一致范数中记 $H$ 为 $\{e^{-x}P(x):P\text{ 是多项式}\}$ 的闭包。若某 $a\ge1$ 的全部 $x^j e^{-ax}$ 都在 $H$ 中，取 $a<b<2a$ 并对 $e^{-(b-a)x}$ 作 Taylor 展开。乘 $x^j e^{-ax}$ 后的误差不超过
$$
\frac{(b-a)^m}{m!}\sup_{x\ge0} x^{m+j}e^{-ax}
=O\bigl(((b-a)/a)^m m^{j-1/2}\bigr)\longrightarrow0
$$
（固定 $j$，由同一极值计算与 Stirling 公式）。截断和都在 $H$ 中，故全部 $x^j e^{-bx}$ 也在 $H$ 中。从 $a=1$ 起，经过有限次比值小于 $2$ 的递增步骤，即可到达任意 $p\ge1$。取 $j=0$ 得所求多项式。

---
