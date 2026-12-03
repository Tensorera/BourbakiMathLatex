## 题面

¶ 设 g 是 ]0, +∞[ 上的连续递增函数。

a) 证明：若 $\liminf_{x\to +\infty}g(x) / x = 0$ ，则在一点处取给定值的方程 $u(x + 1) - u(x) = g(x)$ 的凸解至多只有一个（注意，对一切 $h > 0$ ，函数 $v(x) = u(x + h) - u(x)$ 是满足方程 $v(x + 1) - v(x) = g(x + h) - g(x)$ 的递增函数，并应用 exerc. 1 a））。

b) 证明：若 g 在 $]0, +\infty[$ 上是凹的，则方程 $u(x+1) - u(x) = g(x)$ 存在凸解；这个方程在一点处取给定值的凸解存在且唯一，当且仅当 $\lim_{x \to +\infty} g(x)/x = 0$ （cf.~exerc. 1 b））。

c) 以下设 $g$ 在 $]0, +\infty[$ 上递增且凹，并且 $\lim_{x \to +\infty} g(x) / x = 0$ 。对每对数 $h > 0$ 、$k > 0$ 以及每个有限实值函数 $f$ （定义在 $]0, +\infty[$ 上），令

$$
\varDelta \Big (f (x); h, k \Big) = \frac {f (x + h) - f (x)}{h} - \frac {f (x) - f (x - k)}{k}
$$

对 x > k。证明：若 u 是方程 $u(x + 1) - u(x) = g(x)$ 的一个凸解，则有 $\lim_{x \to +\infty} \Delta(u(x); h, k) = 0$ （对一切 h > 0 与 k > 0）（利用 VII, p.~325 的 exerc. 1 b) 中 $u_{r}^{\prime}$ 的表达式）。

$d$ ）用 $c$ ）的记号证明：存在常数 $\alpha$ ，使得 $u(x) = v(x) + \alpha$ ，其中

$$
v (x) = \int_ {1} ^ {x} g (t) d t - \frac {1}{2} g (x) + R (x)
$$

这里令

$$
\mathrm{R} (x) = \sum_ {n = 0} ^ {\infty} h (x + n), \quad h (x) = \int_ {x} ^ {x + 1} g (t) d t - \frac {1}{2} (g (x + 1) + g (x));
$$

并且有

$$
0 \leqslant \mathrm{R} (x) \leqslant \frac {1}{2} (g (x + \frac {1}{2}) - g (x)).
$$

（注意 $v(x + 1) - v(x) = g(x)$ ，且 $\lim_{x\to +\infty}\Delta (v(x);h,k) = 0$ （不论 $h > 0$ 与 $k > 0$ 如何）。）

## 解答

---
