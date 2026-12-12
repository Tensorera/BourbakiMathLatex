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

a) 题面恒等式第一项有误。例如 \(h=1,v=x,u=0\) 于 \(0<x<1\) 时，右边为 \(1/x^2\)，而左边为零。正确的恒等式为
\[
h u'^2=-\frac{u^2}{v}(h v')'
+h v^2((u/v)')^2+\left(\frac{u^2 h v'}v\right)' .
\tag{1}
\]
展开平方，得到 \(h u'^2-2huu'v'/v+h u^2(v'/v)^2\)。最后一项的导数与它相加，交叉项抵消，留下 \(h u'^2+(u^2/v)(hv')'\)，即证。下文在紧子区间积分，可用局部绝对连续原函数的乘积法则和 (1) 的几乎处处形式。

b) 令 \(h=w/v'\)，\(B(x)=u(x)^2w(x)/v(x)\)，\(E(c,x)=\int_c^x h u'^2\)。由 \(w\) 递减，
\[
\int_c^x 1/h=\int_c^x v'/w\le(v(x)-v(c))/w(x)\le v(x)/w(x).
\]
柯西–施瓦茨给出 \(|u(x)-u(c)|^2w(x)/v(x)\le E(c,x)\)。取 \(c\downarrow a\) 的一个子列使 \(u(c)\to0\)，得到 \(0\le B(x)\le E(a,x)\)，故 \(B(x)\to0\) 于 \(a\)，且 \(B\) 有界。此时 (1) 中 \(hv'=w\)，对 \([c,x]\) 积分并去掉平方项，得到
\[
E(c,x)\ge -\int_c^x (w'/v)u^2+B(x)-B(c).
\]
先令 \(c\downarrow a\)，再令 \(x\uparrow b\)。因 \(-(w'/v)u^2\ge0\)，其积分存在且由总能量控制；沿 \(B\) 达上极限的子列取极限，即得 (*)。这里即使 \(w/v'\) 在个别内部点附近无界，有限能量假设也足以作加权积分，上述计算可按 Lebesgue 积分进行。

c) 由 \(u(c_j)\to0\) 及柯西–施瓦茨，先得 \(u(x)^2/x\le\int_0^x u'^2\)，所以 \(u(x)^2/x\to0\)。在 (1) 中取 \(h=1,v=x^\alpha\)。积分后去掉平方项，得
\[
\int_c^1 u'^2\ge\alpha(1-\alpha)\int_c^1(u/x)^2
+\alpha u(1)^2-\alpha u(c)^2/c.
\]
先取 \(\alpha=1/2\) 并令 \(c\downarrow0\)，得到 \((u/x)^2\) 可积。对每个 \(\alpha>0\) 再作同一极限即得题式。

d) 取 \(v=x^\alpha,\ h=x^{1-\alpha}K\)，则 \(hv'=\alpha K\)。(b) 中的柯西估计给出 \(x^{-\alpha}K(x)u(x)^2\le\alpha^{-1}\int_0^x h u'^2\)，所以在零端趋零。对 \(x>c>0\) 同样有
\[
\frac{K(x)}{x^\alpha}(u(x)-u(c))^2\le\alpha^{-1}\int_c^x h u'^2.
\]
固定 \(c\)，常数 \(u(c)\) 乘 \(\sqrt{K(x)/x^\alpha}\) 趋零，再令 \(c\to\infty\)，得到无穷端亦趋零。对 (1) 积分，去掉平方项并取两端极限，即得非负函数 \(-x^{-\alpha}K'u^2\) 可积及所求不等式。此处单调且处处可微的 \(K\) 在每个紧子区间上绝对连续，可用 II §2 习题 8 中的性质 \(N\) 论证。代入 \(\alpha=1/2,K=x^{-1/2}\) 时，\(h=1\)、\(-\alpha x^{-\alpha}K'=1/(4x^2)\)，得最后一式。

e) 令 \(F=Ku^2\)，记题给的两个有限积分为 \(A,B\)。由柯西–施瓦茨，\(\int_0^\infty |Kuu'|\le\sqrt{AB}\)。因 \(F'=K'u^2+2Kuu'\) 且 \(K'u^2\ge0\)，在无穷处 \(F\) 有非负的扩展极限：减去 \(2\int_1^x Kuu'\) 后成为递增函数。由 \(\int_1^\infty x^\alpha F(x)dx<\infty\) 和 \(\alpha\ge-1\)，该极限只能为零。对 \([c,R]\) 积分 \(F'\) 后令 \(R\to\infty\)，用 \(F(c)\ge0\) 得 \(\int_c^\infty K'u^2\le2\sqrt{AB}\)，再令 \(c\downarrow0\)。取 \(\alpha=b-a\)、\(K=x^{a+b}\)，即得外尔不等式；即使 \(K\) 的零端导数无定义，上述推导也只使用正区间。

f) 设 \(P=(\alpha-x)^{\alpha-1}x^{1-\alpha}\)、\(z=e^{-x}u\)、\(H=e^{2x}P\)，则 \(P u'(u'-2u)=H(z'^2-z^2)\)。取 \(v=x^\alpha e^{-x}\)，直接求导得
\[
Hv'/v=e^{2x}(\alpha-x)^\alpha x^{-\alpha},\qquad
-(Hv')'/v=H .
\]
所以 (1) 写成 \(H(z'^2-z^2)=Hv^2((z/v)')^2+(H z^2v'/v)'\)。端点项 \(P u^2(\alpha-x)/x\) 在零端趋零，因为 \(u(0)=0\) 且 \(u'\) 有界给出 \(u(x)=O(x)\)，而 \(0<\alpha<2\)。在右端也趋零，因为含因子 \((\alpha-x)^\alpha\)，其余有界。积分后余下非负平方项，得所求不等式。

g) 积分 \((e^{-2x}u^2)'=2e^{-2x}(uu'-u^2)\) 得
\[
\int_0^b e^{-2x}uu'=\tfrac12 e^{-2b}u(b)^2+\int_0^b e^{-2x}u^2.
\]
用此式展开 \(\int_0^b e^{-2x}(u'-u)^2\ge0\)，则
\[
\int_0^b e^{-2x}u'^2\ge\int_0^b e^{-2x}uu'+\tfrac12 e^{-2b}u(b)^2 .
\]

h) 由柯西–施瓦茨，\(uu'\) 绝对可积，因而由 \((u^2)'=2uu'\) 得 \(u^2\) 在两端有有限极限，均因 \(u^2\) 可积而为零。分别在 \((-\infty,t]\) 与 \([t,\infty)\) 积分，得到 \(u(t)^2=2\int_{-\infty}^t uu'=-2\int_t^\infty uu'\)。把两个绝对值估计平均，得 \(u(t)^2\le\int_\mathbb R |uu'|\le(\int u^2\int u'^2)^{1/2}\)。开平方即得所求。

---
