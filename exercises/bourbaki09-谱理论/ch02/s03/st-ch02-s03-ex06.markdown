## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

设 $f \colon \mathbf{R} \to \mathbf{R}$ 与 $g: \mathbf{R} \to \mathbf{C}$ 是两个函数。我们假设 $f \in \mathrm{L}^{\infty}(\mathbf{R})$ 且 $g \in \mathrm{L}^{1}(\mathbf{R})$，$\int_{\mathbf{R}} g(x) dx = 1$，并且 $\mathcal{F}(g)$ 不取零值。我们假设 $f$ 是缓减的，即：对满足 $y > x$（$y - x$ 趋于 0 且 $x \to +\infty$）的 y、x，有

$$
\liminf (f (y) - f (x)) \geqslant 0.
$$

若 $(g*f)(x)$ 趋于 $\ell$（当 x 趋于 $+\infty$），则 $f(x)$ 趋于 $\ell$（当 x 趋于 $+\infty$）。

## 解答

Wiener 的 Tauber 定理给出，任意 $L^1(\mathbf R)$ 中积分为 $1$ 的核与 $f$ 的卷积均趋于 $\ell$。特别取实非负的核可知 $\ell$ 为实数。

由缓减条件，对每个 $\varepsilon>0$，存在 $\delta>0$ 和 $X$，使 $x\ge X,\ 0\le t\le\delta$ 时 $f(x+t)\ge f(x)-\varepsilon$。若此形式不成立，可取 $x_n\ge n$ 和 $0<t_n\le1/n$ 违反原条件。由同一不等式，$x\ge X+\delta$ 时还有 $f(x-t)\le f(x)+\varepsilon$。因此对充分大的 $x$，
$$
\frac1\delta\int_0^\delta f(x-t)dt-\varepsilon
\le f(x)\le
\frac1\delta\int_0^\delta f(x+t)dt+\varepsilon.
$$
两个平均均是上述卷积，因而都趋于 $\ell$。取上下极限再令 $\varepsilon\downarrow0$，得到 $f(x)\to\ell$。

---
