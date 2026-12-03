## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

设 $g$ 是满足练习 3 的假设的函数。此外，设 $g \geqslant 0$ 且 $\liminf_{x \to 0} g(x) > 0$。设 $f$ 是 $]0, +\infty[$ 上的有下界的实值可测函数。若

$$
\lim _ {x \to + \infty} \frac {1}{x} \int_ {0} ^ {+ \infty} g \left(\frac {t}{x}\right) f (t) d t = \ell
$$

则

$$
\sigma (x) = \frac {1}{x} \int_ {0} ^ {x} f (t) d t
$$

趋于 $\ell$（当 $x$ 趋于 $+\infty$）。（证明 $\sigma$ 对 $x \geqslant 1$ 是有界的，再证明 $\sigma$ 是缓减的，然后证明

$$
\frac {1}{x} \int_ {0} ^ {+ \infty} g \left(\frac {t}{x}\right) \sigma (t) d t
$$

趋于 $\ell$（当 $x$ 趋于 $+\infty$）。）

## 解答

按题面，仅要求 $f$ 有下界，结论不成立。法文原版 II.311 页也只写了有下界。问题出在 $t$ 接近 $0$ 时 $f(t)$ 可很大，$g(t/x)$ 的随动峰可以持续探测到这部分质量。

**反例。** 在对数坐标中，若 $F(u)=f(e^u)$、$c(v)=e^{-v}g(e^{-v})$，则题设中的平均在 $x=e^u$ 处等于 $(c*F)(u)$。取非负的 $\rho\in C_c^\infty((-1,1))$，使 $\sum_{n\in\mathbf Z}\rho(s-n)=1$。可先取在 $[-1/2,1/2]$ 上严格正的光滑鼓包，再除以其平移之和。取 $A_n=2^{n^2}$、$R_n=10n^3$，并取积分 $1$ 的非负光滑 $\eta_n$，支集在 $(-2^{-n},2^{-n})$。定义
$$
F(u)=\sum_{n\ge1}A_n\eta_n(u+R_n),\qquad
c_0(v)=\tfrac12e^{-|v|}+\varepsilon B(v),\qquad
B(v)=\sum_{m\ge1} A_m^{-1}\rho(v-R_m-m).
$$
$f(t)=F(\log t)$ 非负、支持在 $(0,1)$，且 $\int_0^1 f(t)dt=\int e^u F(u)du<\infty$，因为 $\sum_n A_n e^{-R_n+2^{-n}}<\infty$。因此 $\sigma(x)\to0$。

以角频率记 Fourier 变换，则 $(1+\xi^2)|\widehat B(\xi)|\le\|B-B''\|_1<\infty$，而 $\tfrac12e^{-|v|}$ 的变换是 $(1+\xi^2)^{-1}$。取充分小的 $\varepsilon>0$，$\widehat c_0$ 处处非零。令 $M=\int c_0$，并取 $g(t)=c_0(-\log t)/(Mt)$。它积分为 $1$，Mellin 变换处处非零，且 $0<t<1$ 时 $g(t)\ge1/(2M)$。

当 $u\to+\infty$，基项 $\tfrac12e^{-|\cdot|}*F$ 等于 $\tfrac12 e^{-u}\int e^sF(s)ds$，趋于 $0$。在 $B*F$ 中，配对 $m=n$ 给出
$$
\sum_{n\ge1}(\rho*\eta_n)(u-n)\longrightarrow 1.
$$
实际上与 $\sum_{n\ge1}\rho(u-n)=1$ 相比，每项误差至多 $\|\rho'\|_\infty 2^{-n}$，且只有与 $u$ 相距至多 $2$ 的下标能贡献。配对 $m<n$ 的支集位于负半轴，因为其中心为 $R_m+m-R_n$。配对 $m>n$ 的总贡献在 $u\to+\infty$ 时为零。对任意固定 $N$，$m\le N$ 的有限项最终消失，其余一致由
$$
\|\rho\|_\infty\sum_{m>N} A_m^{-1}\sum_{n<m}A_n
$$
控制，级数收敛且尾部趋零。因而题设中的平均趋于 $\varepsilon/M>0$，与 $\sigma(x)\to0$ 不同。

**加上 $\sigma$ 在 $0$ 附近有界时的结论。** 例如 $f$ 在 $0$ 附近有界即足够。加一个常数可设 $f\ge0$。记题设平均为 $I(x)$。因 $g(v)\ge c>0$ 在 $0<v<\delta$ 上成立，$I(x)\ge c\delta\,\sigma(\delta x)$，故 $\sigma$ 在无穷远有界，且 $f$ 在每个有限区间上可积。增加的条件使 $\sigma$ 在全域有界。又对 $y\ge x$ 有 $\sigma(y)\ge(x/y)\sigma(x)$，故 $\sigma(e^u)$ 在 $u\to+\infty$ 时缓减。

由 Tonelli 定理，
$$
\int_0^\infty g(v)\sigma(xv)\,dv
=\int_0^1 I(xs)\,ds
=\frac1x\int_0^x I(t)\,dt.
$$
左端有界，所以 $I$ 在每个 $(0,x)$ 上可积。既然 $I(x)\to\ell$，右端也趋于 $\ell$。对数坐标下，$e^{-v}g(e^{-v})$ 是积分 $1$、Fourier 变换无零点的 $L^1$ 核。对 $\sigma(e^u)$ 使用练习 6，得到 $\sigma(x)\to\ell$。

---
