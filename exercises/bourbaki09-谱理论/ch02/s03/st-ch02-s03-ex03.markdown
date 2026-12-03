## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

设 $g$ 是定义在 $]0, +\infty[$ 上的复值函数，关于 Lebesgue 测度可积。我们假设 $\int_0^{+\infty} g(t)dt = 1$，且 $\int_0^{+\infty} g(t)t^{ix}dt \neq 0$（对所有 $x \in \mathbf{R}$）。设 $f$ 是 $]0, +\infty[$ 上的复值可测有界函数，使得 $\frac{1}{x}\int_0^{+\infty} g(t/x)f(t)dt$ 趋于一个有限极限 $\ell$（当 $x$ 趋于 $+\infty$）。

**a)** 对定义在 $]0, +\infty[$ 上的、关于 Lebesgue 测度可积且积分为 1 的任意复值函数 h，我们有

$$
\lim _ {x \to + \infty} \frac {1}{x} \int_ {0} ^ {+ \infty} h \left(\frac {t}{x}\right) f (t) d t = \ell .
$$

特别地，

$$
\lim _ {x \rightarrow + \infty} \frac {1}{x} \int_ {0} ^ {x} f (t) d t = \ell .
$$

$(\text{设 } g_1(t) = tg(t), h_1(t) = th(t), \text{ 我们有 } g_1 \in \mathrm{L}^1(\mathbf{R}_+^*) ; \text{ Fourier 变换 } \mathcal{F}(g_1) \text{ 不取零值且 } \check{g}_1 * f \text{ 趋于 } \ell, \text{ 因此 } h_1 * f \text{ 趋于 } \ell.)$ b) 若 $f(t)$ 在 $\mathbf{R}_+^*$ 上是缓变的（当 $t$ 趋于 $+\infty$），则 $f$ 趋于 $\ell$（当 $t$ 趋于 $+\infty$）。

## 解答

**a)** 在乘法群 $H=\mathbf R_+^*$ 上写 $d^\times t=dt/t$，并令 $k_g(u)=u^{-1}g(1/u)$。则 $\int_H k_g\,d^\times u=1$，且
$$
(k_g*f)(x)=\int_0^\infty g(v)f(xv)\,dv
=\frac1x\int_0^\infty g(t/x)f(t)\,dt.
$$
$k_g$ 的 Fourier 变换在特征标 $u\mapsto u^{iy}$ 处化为题给的 Mellin 积分，至多改参数 $y$ 的符号，因而处处非零。由 Wiener 的 Tauber 定理 II.253 页推论 2 a)，任何积分为 $1$ 的 $L^1(H)$ 核与 $f$ 的卷积也沿 $x\to+\infty$ 趋于 $\ell$。给 $h$ 取 $k_h(u)=u^{-1}h(1/u)$ 即得一般式，再取 $h=1_{(0,1)}$ 即得 Cesàro 平均的结论。

**b)** 若 $f$ 在该群上沿 $+\infty$ 缓变，给定 $\varepsilon>0$，取一个充分小的单位元邻域 $U$，使对充分大的 $x$ 及 $u\in U$ 有 $|f(xu^{-1})-f(x)|\le\varepsilon$。取支集在 $U$ 内的非负积分 $1$ 的核 $k$，便有 $|(k*f)(x)-f(x)|\le\varepsilon$。而 a) 给出 $(k*f)(x)\to\ell$。令 $\varepsilon$ 趋于零得结论。

---
