## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

设 $f \in \mathrm{L}^{\infty}([0, +\infty([)\text{ 且 } k \in \mathbf{R}_{+}^{*}. \text{ 若}$

$$
\lim _ {x \to + \infty} \frac {1}{x} \int_ {0} ^ {+ \infty} e ^ {- t / x} f (t) d t = \ell
$$

则

$$
\lim _ {x \rightarrow + \infty} \frac {k}{x ^ {k}} \int_ {0} ^ {x} (x - t) ^ {k - 1} f (t) d t = \ell
$$

（利用函数 $g(t) = e^{-t}$，以及 $h(t) = k(1 - t)^{k-1}$（对 $0 \leqslant t \leqslant 1$；$h(t) = 0$ 对 $t > 1$）。）

## 解答

取 $g(v)=e^{-v}$（$v>0$）。它的积分为 $1$，且 $\int_0^\infty g(v)v^{iy}dv=\Gamma(1+iy)$ 对每个实 $y$ 不为零。题设正是练习 3 a) 的输入。取 $h(v)=k(1-v)^{k-1}$（$0<v<1$），在其余处为零。因 $k>0$，此函数可积，且积分为 $1$。所得极限中的表达式为
$$
\frac1x\int_0^\infty h(t/x)f(t)dt
=\frac{k}{x^k}\int_0^x(x-t)^{k-1}f(t)dt.
$$
由该练习，它趋于 $\ell$。

---
