## 题面

a) 若 $h, u, v'$ 是开区间 $]a, b[$ （$\mathbf{R}$ 中的）上实规则函数的原函数，若 $v$ 是 $v'$ 的原函数，并且 $v(x) > 0$ 在该区间上成立，则有雷德赫费尔恒等式

$$
h u ^ {\prime 2} = - h \mathrm{D} \left(\frac {h v ^ {\prime}}{v}\right) + h v ^ {2} \left(\mathrm{D} \left(\frac {u}{v}\right)\right) ^ {2} + \mathrm{D} \left(\frac {u ^ {2} h v ^ {\prime}}{v}\right)
$$

在 ]a, b[ 中使诸导数有定义的点处成立。

\* b) 设 $v$ ，$w$ 是两个 $> 0$ 的函数，定义在 $]a$ ，$b[$ 上，它们分别是规则函数 $v' > 0$ 与 $w' \leqslant 0$ 的原函数。由 $a)$ 推出：对每个函数 $u$ ，只要它是规则函数 $u'$ 在 $]a$ ，$b[$ 上的原函数且满足 $\liminf_{x \to a, x > a} u(x) = 0$ ，则由积分 $\int_{a}^{b} \frac{w(x)}{v'(x)} u'^2(x) dx$ 收敛这一假设可以推出积分 $\int_{a}^{b} \frac{w'(x)}{v(x)} u^2(x) dx$ 收敛，并且

$$
\limsup _ {x \to b, x <   b} u ^ {2} (x) w (x) / v (x)
$$

是有限的，而且有不等式

$$
\int_ {a} ^ {b} \frac {w (x)}{v ^ {\prime} (x)} u ^ {\prime 2} (x) d x \geqslant - \int_ {a} ^ {b} \frac {w ^ {\prime} (x)}{v (x)} u ^ {2} (x) d x + \operatorname * {l i m s u p} _ {x \to b, x <   b} \frac {u ^ {2} (x) w (x)}{v (x)}.\tag{*}
$$

（令 $h = w / v'$ ，首先注意 $\int_{c}^{x} dt / h(t) \leqslant v(x) / w(x)$ 对 $a < c < x < b$ 成立，并注意由柯西–施瓦茨不等式

$$
(u (x) - u (c)) ^ {2} \leqslant \left(\int_ {c} ^ {x} h (t) u ^ {\prime 2} (t) d t\right) \left(\int_ {c} ^ {x} \frac {d t}{h (t)}\right),\tag{**}
$$

可以推出

$$
\liminf _ {x \to a, x > a} u ^ {2} (x) w (x) / v (x) = 0,
$$

然后对雷德赫费尔恒等式积分。）

c) 由 (*) 推出：若 u 是 ]0, 1] 上一个规则函数的原函数，若

$$
\liminf _ {x \to 0, x > 0} u (x) = 0
$$

且积分 $\int_0^1 u'^2 (t)dt$ 收敛，则 $\int_0^1 (u(t) / t)^2 dt$ 也收敛，并且对一切 $\alpha > 0$ 有不等式

$$
\int_ {0} ^ {1} u ^ {\prime 2} (t) d t \geqslant \alpha (1 - \alpha) \int_ {0} ^ {1} \left(\frac {u (t)}{t}\right) ^ {2} d t + \alpha u ^ {2} (1).
$$

d) 设 $\alpha$ 是一个 >0 的数，K 是一个 >0 、可导且递减的函数，定义在 $]0, +\infty[$ 上，使得 $\lim_{x \to +\infty} K(x) = 0$ 。若 u 是 $]0, +\infty[,$ 上一个规则函数的原函数，满足 $\liminf_{x \to 0, x > 0} u(x) = 0$ ，并且积分 $\int_{0}^{+\infty} x^{1-\alpha} K(x) u'^{2}(x) dx$ 收敛，则函数 $x^{-\alpha} K(x) u^{2}(x)$ 当 x 趋于 0 或趋于 $+\infty$ 时趋于 0 ，且积分

$$
\int_ {0} ^ {+ \infty} x ^ {- \alpha} \mathrm{K} ^ {\prime} (x) u ^ {2} (x) d x
$$

收敛，并且有

$$
\int_ {0} ^ {+ \infty} x ^ {1 - \alpha} \mathrm{K} (x) u ^ {\prime 2} (x) d x \geqslant - \alpha \int_ {0} ^ {+ \infty} x ^ {- \alpha} \mathrm{K} ^ {\prime} (x) u ^ {2} (x) d x
$$

（在雷德赫费尔恒等式中取 $v(x) = x^{\alpha}$ ，$h(x) = x^{1 - \alpha}\mathrm{K}(x)$ ）。

特别地，取 $\alpha = \frac{1}{2}$ 与 $\mathrm{K}(x) = x^{-1 / 2}$ ，有

$$
4 \int_ {0} ^ {+ \infty} u ^ {\prime 2} (x) d x \geqslant \int_ {0} ^ {+ \infty} \left(\frac {u (x)}{x}\right) ^ {2} d x
$$

（哈代–李特尔伍德不等式）。

e) 设 $\alpha \geqslant -1$ ，设 $K$ 是一个 $\geqslant 0$ 、可导且递增的函数，定义在 $[0, +\infty[$ 上。假设积分

$$
\int_ {0} ^ {+ \infty} x ^ {- \alpha} \mathrm{K} (x) u ^ {\prime 2} (x) d x \quad \text { and } \quad \int_ {0} ^ {+ \infty} x ^ {\alpha} \mathrm{K} (x) u ^ {2} (x) d x
$$

收敛。则 $\mathrm{K}(x)u^{2}(x)$ 当 x 趋于 $+\infty$ 时趋于 0 ，并且有

$$
\int_ {0} ^ {+ \infty} \mathrm{K} ^ {\prime} (x) u ^ {2} (x) d x \leqslant 2 \left(\int_ {0} ^ {+ \infty} x ^ {- \alpha} \mathrm{K} (x) u ^ {\prime 2} (x) d x\right) ^ {1 / 2} \left(\int_ {0} ^ {+ \infty} x ^ {\alpha} \mathrm{K} (x) u ^ {2} (x) d x\right) ^ {1 / 2}
$$

（在雷德赫费尔恒等式中取 $v(x) = \exp(-cx^{\alpha})$ ，其中取适当的常数 $c$ ）。

特别地，若 a 与 b 是使 $b + 1 \geqslant a$ 且 $a + b \geqslant 0$ 的常数，则有

$$
(a + b) \int_ {0} ^ {+ \infty} x ^ {a + b - 1} u ^ {2} (x) d x \leqslant 2 \left(\int_ {0} ^ {+ \infty} x ^ {2 a} u ^ {\prime 2} (x) d x\right) ^ {1 / 2} \left(\int_ {0} ^ {+ \infty} x ^ {2 b} u ^ {2} (x) d x\right) ^ {1 / 2}
$$

只要右端的积分收敛（推广的 H. 外尔不等式）。

$f)$ 若 $0 < \alpha < 2$ ，且 $u$ 是 $[0, \alpha]$ 上一个规则函数的原函数，并满足 $u(0) = 0$ ，则有

$$
\int_ {0} ^ {\alpha} (\alpha - x) ^ {\alpha - 1} x ^ {1 - \alpha} u ^ {\prime} (x) \left(u ^ {\prime} (x) - 2 u (x)\right) d x \geqslant 0
$$

（推广的奥皮亚尔不等式）。（适当应用 (*) ，把 $u(x)$ 换成 $e^{-x}u(x)$ 。）

$g$ ) 若 $u$ 是 $[0,b]$ 上一个规则函数的原函数，且 $u(0) = 0$ ，则

$$
\int_ {0} ^ {b} e ^ {- 2 x} u ^ {\prime 2} (x) d x \geqslant \int_ {0} ^ {b} e ^ {- 2 x} u (x) u ^ {\prime} (x) d x + \frac {1}{2} u ^ {2} (b) e ^ {- 2 b}
$$

（赫拉夫卡不等式）（用与 $f$ 中相同的方法）。

h) 若 u 是 R 上一个规则函数的原函数，则对一切 $t \in R$ ，

$$
| u (t) | \leqslant \left(\int_ {- \infty} ^ {+ \infty} u ^ {\prime 2} (x) d x\right) ^ {1 / 4} \left(\int_ {- \infty} ^ {+ \infty} u ^ {2} (x) d x\right) ^ {1 / 4}
$$

只要右端的两个积分收敛（考虑两个区间 $]-\infty,t]$ 与 $[t,+\infty[$ ；在这两个区间上都取 $v(x)=e^{\alpha x}$ ，在第一个区间上取 $h(x)=1/\alpha$ ，在第二个区间上取 $h(x)=-1/\alpha$ ，然后适当选取 $\alpha>0$ ）。$^{*}$

## 解答

---
