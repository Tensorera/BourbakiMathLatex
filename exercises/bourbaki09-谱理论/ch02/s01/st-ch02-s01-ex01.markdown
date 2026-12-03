## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个非零实数 t，我们记 $s(t) = t/|t|$，并置 $s(0) = 0$（符号函数）。

若 E 是一个拓扑向量空间，$(x_{h})_{h\in\mathbf{Z}}$ 是 E 的元素的一个族，我们称通项为 $x_{h}$ 的级数在 E 中对称收敛到 $x\in E$，如果序列 $(s_{n})_{n\geqslant1}$（由

$$
s _ {n} = \sum_ {- n \leqslant h \leqslant n} x _ {h}
$$

所定义）在 E 中收敛到 $x$。

局部紧拓扑空间 X 上的概率测度是总质量为 1 的正测度。我们用 $\mathcal{P}(\mathrm{X})$ 表示 X 上概率测度所成的集合。

除另有说明外，G 表示一个局部紧交换拓扑群。

**a)** 设 $\omega, p, q \in \mathbf{R}$ 满足 $p \leqslant q$。我们置 $f(x) = e^{i\omega x}$（当 $p \leqslant x \leqslant q$ 时），$f(x) = 0$（当 $x > q$ 或 $x < p$ 时）。则对 $y \in \mathbf{R}$，有

$$
\mathcal {F} (f) (y) = i \frac {e ^ {i p (\omega - 2 \pi y)} - e ^ {i q (\omega - 2 \pi y)}}{\omega - 2 \pi y}.
$$

**b)** 设 $\omega \in \mathbf{R}$，$\beta > 0$。我们置 $f(x) = e^{(-\beta + i\omega)x}$（当 $x \geqslant 0$ 时），$f(x) = 0$（当 $x < 0$ 时）。则对 $y \in \mathbf{R}$，有

$$
\mathcal {F} (f) (y) = \frac {i}{\omega - 2 \pi y + i \beta}.
$$

**c)** 设 $a > 0$。我们置 $f(x) = \frac{1}{a} e^{-a|x|}$（$x \in \mathbf{R}$）。则对 $y \in \mathbf{R}$，有

$$
\mathcal {F} (f) (y) = \frac {2}{4 \pi^ {2} y ^ {2} + a ^ {2}}.
$$

$d)$ 我们置 $f(x) = e^{-\pi x^2}$（$x \in \mathbf{R}$）。则对 $y \in \mathbf{R}$，有 $\mathcal{F}(f)(y) = e^{-\pi y^2}$。（求出 $f$ 的 Fourier 变换所满足的一阶线性微分方程，并利用 FVR，VII，§1，第 3 节的公式 $\int_0^{+\infty} e^{-t^2} dt = \frac{1}{2} \sqrt{\pi}$。）

**e)** 设 $n \in N$，并设 Q 是 $R^{n}$ 上的一个正定二次型。设 $\sigma$ 是 $R^{n}$ 上满足 $\mathrm{Q}(x) = \| \sigma(x) \|^{2}$ 的线性映射。设 $Q^{*}$ 是满足 $\mathrm{Q}^{*}(y) = \|^{t} \sigma^{-1}(y) \|^{2}$（对所有 $y \in R^{n}$）的正定二次型。设 $z \in C$ 是满足 $\mathcal{I}(z) > 0$ 的复数。从 $R^{n}$ 到 C 的、由 $f(x) = \exp(i\pi z\mathrm{Q}(x))$ 定义的函数 f 属于 $\mathcal{S}(\mathbf{R}^{n})$，且我们有

$$
\mathscr {F} (f) (y) = | \det (\sigma) | ^ {- 1} \left(\frac {i}{z}\right) ^ {n / 2} \exp (i \pi z ^ {- 1} Q ^ {*} (y))
$$

对所有 $y \in R^{n}$ 成立。

$f)$ 设 $f \in \mathcal{C}(\mathbf{R})$ 为由 $f(x) = (\sin(\pi x)/(\pi x))^2$（当 $x \neq 0$ 时）与 $f(0) = 1$ 所定义的函数。我们有 $\mathcal{F}(f)(y) = 0$（当 $|y| > 1$ 时），否则 $\mathcal{F}(f)(y) = 1 - |y|$。设 $g(x) = xf(x)$。我们有 $\mathcal{F}(g)(y) = 0$（当 $|y| > 1$ 时），否则 $\mathcal{F}(g)(y) = s(y)/(2i\pi)$。

## 解答

采用 $\widehat f(y)=\int f(x)e^{-2\pi ixy}\,dx$。

**a)** 设 $u=\omega-2\pi y$，积分是 $\int_p^q e^{iux}\,dx=i(e^{ipu}-e^{iqu})/u$。$u=0$ 时连续取值 $q-p$。

**b)** 积分 $\int_0^\infty e^{(-\beta+iu)x}\,dx=(\beta-iu)^{-1}=i/(u+i\beta)$。

**c)** 按 $x$ 的正负分开，得 $a^{-1}[(a+2\pi iy)^{-1}+(a-2\pi iy)^{-1}]$，化简即得题式。

**d)** 记 $F=\widehat f$。由 $f'=-2\pi xf$ 以及分部积分得 $F'=-2\pi yF$，而高斯积分给出 $F(0)=1$。

**e)** 令 $w=-iz$，则 $\Re w>0$。反复求导只产生多项式因子，故正定高斯函数属于 Schwartz 空间。对实数 $w>0$，由变量代换 $u=\sqrt w\,\sigma x$ 及 d) 的逐坐标应用，
$$
\widehat f(y)=|\det\sigma|^{-1}w^{-n/2}e^{-\pi Q^*(y)/w}.
$$
两边在右半平面全纯，故公式在该半平面成立，幂取正实轴上为正的分支。换回 $z$ 时指数应为 $-i\pi z^{-1}Q^*(y)$。题面的正号使 $z=i$ 时的变换在无穷远增长。

**f)** 令 $I=\mathbf1_{[-1/2,1/2]}$。其反变换为 $\sin(\pi x)/(\pi x)$，而 $I*I=(1-|\cdot|)_+$，由变换乘积公式得 $\widehat f=I*I$。$g\in L^2$，分布导数公式给出 $\widehat g=i\partial_y\widehat f/(2\pi)$，即 $s(y)/(2i\pi)$ 在 $|y|<1$，外部为零。作为 $L^2$ 函数，在 $y=\pm1$ 的两点取值可按题面约定。

---
