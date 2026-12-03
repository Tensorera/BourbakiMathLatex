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

对每个复数 $s$（满足 $\mathcal{R}(s) > 1$），我们记

$$
\zeta (s) = \sum_ {n \geqslant 1} \frac {1}{n ^ {s}}
$$

（“Riemann ζ 函数”）。

**a)** 函数 $\zeta$ 在 $\mathbf{C}$ 的由复数 $s$（满足 $\mathcal{R}(s) > 1$）所组成的开集上是全纯的。

**b)** 对 $y\in \mathbf{R}_+^*$，置

$$
\theta (y) = \sum_ {n \in {\bf Z}} e ^ {- \pi n ^ {2} y};
$$

此级数在 $R_{+}^{*}$ 的紧子集上绝对且一致收敛。对每个满足 $\mathcal{R}(s)>1$ 的 s，有

$$
\pi^ {- s / 2} \Gamma (s / 2) \zeta (s) = \frac {1}{2} \int_ {0} ^ {+ \infty} \theta (y) y ^ {s / 2} \frac {d y}{y}
$$

（关于复平面中的 Γ 函数，参看 FVR，VII，第 10 页。）

**c)** 对每个 $y \in R_{+}^{*}$，有 $\theta(y^{-1}) = \sqrt{y}\theta(y)$。（利用 Poisson 公式与习题 1。）

**d)** 对每个 $s$（满足 $\mathcal{R}(s) > 1$），有

$$
\pi^ {- s / 2} \Gamma (s / 2) \zeta (s) = \frac {1}{s (s - 1)} + \frac {1}{2} \int_ {1} ^ {+ \infty} (\theta (y) - 1) (y ^ {s / 2} + y ^ {(1 - s) / 2}) \frac {d y}{y}.
$$

**e)** 存在唯一的在 $\mathbf{C} = \{1\}$ 上的全纯函数，它在实部 $>1$ 的复数所成的开集上的限制与 $\zeta$ 相一致。这个函数仍记作 $\zeta$，满足 $(s - 1)\zeta(s) \to 1$（当 $s \to 1$ 时）（*换言之，它在 $s = 1_*$ 处有一个留数为 1 的单极点。）

**f)** 由下式定义的函数 $\Lambda$

$$
\Lambda (s) = \pi^ {- s / 2} \Gamma (s / 2) \zeta (s)
$$

在 $\mathbf{C} = \{0,1\}$ 上是全纯的；它在 $s = 0$ 与 $s = 1$ 处有留数为 1 的单极点。我们有 $\Lambda(1 - s) = \Lambda(s)$（对所有 $s \in \mathbf{C} = \{0,1\}$）。

$g)$ 证明对所有 $s \in \mathbf{C}$（满足 $\mathcal{R}(s) > 1$），有

$$
\zeta (s) = \prod_ {p} (1 - p ^ {- s}) ^ {- 1},
$$

其中乘积取遍素数集合，且绝对收敛（“Euler 乘积”）。

**h)** 当 $\sigma > 1$ 趋于 1 时，我们有

$$
\sum_ {p} p ^ {- \sigma} = \log \left(\frac {1}{\sigma - 1}\right) + O (1),
$$

其中求和取遍素数。

**i)** 每个 $s \in C - \{1\}$（满足 $\zeta(s) = 0$）或者形如 $s = -2k$（其中 $k \geqslant 1$ 是整数），或者满足 $0 \leqslant \mathcal{R}(s) \leqslant 1$。

**j)** 我们有 $\zeta(s) \neq 0$（若 $\mathcal{R}(s) = 1$ 且 $s \neq 1$）。（利用 Euler 乘积证明

$$
\zeta (\sigma) ^ {3} \zeta (\sigma + i t) ^ {4} \zeta (\sigma + 2 i t) \geqslant 1
$$

对所有 $\sigma > 1$ 与 $t \in \mathbf{R}$ 成立，然后考察 $t$（满足 $\zeta(1 + it) = 0$）。

## 解答

**a)** 对每个 $\sigma_0>1$，在 $\Re s\ge\sigma_0$ 由 $\sum n^{-\sigma_0}$ 正常收敛，故全纯。

**b)** 对 $y$ 的紧子集用 $e^{-\pi n^2y_{\min}}$ 一致控制。积分内须使用 $\theta(y)-1$，原式若保留常数项，在无穷远发散。用 Gamma 积分逐项求积得
$$
\frac12\int_0^\infty(\theta(y)-1)y^{s/2}\frac{dy}{y}
=\pi^{-s/2}\Gamma(s/2)\zeta(s).
$$
交换由同式使用 $\Re s$ 后的绝对可积性保证。

**c)** $x\mapsto e^{-\pi yx^2}$ 的 Fourier 变换为 $y^{-1/2}e^{-\pi \xi^2/y}$，Poisson 求和给出 $\theta(y)=y^{-1/2}\theta(1/y)$。

**d)** 把 b) 的积分在 $1$ 处分开，下半段换元 $y=1/t$。用 c) 后留下题面中的 $\theta-1$ 积分及 $\tfrac12\int_1^\infty(t^{(1-s)/2}-t^{-s/2})\,dt/t=1/[s(s-1)]$。

**e)** d) 的积分在整个 $s$ 平面全纯，因 $\theta(y)-1$ 指数衰减。再乘以 $\pi^{s/2}/\Gamma(s/2)$ 延拓 $\zeta$，该乘子在 $0$ 有单零点，在 $1$ 取值 $1$，故只余 $1$ 的单极点及留数 $1$。唯一性由恒等定理。

**f)** d) 给出对称式 $\Lambda(1-s)=\Lambda(s)$。留数在 $s=1$ 为 $1$，在 $s=0$ 为 $-1$（题面的 $+1$ 应改正）。

**g)** 由唯一素因数分解，有限素数 Euler 乘积展开为相应自然数的 Dirichlet 级数，再用绝对收敛取极限。因 $\sum_p p^{-\Re s}<\infty$，乘积绝对收敛且非零。

**h)** 实数 $\sigma>1$ 时，取实对数得 $\log\zeta(\sigma)=\sum_p p^{-\sigma}+O(1)$，高阶余项由 $\sum_p p^{-2}$ 控制。e) 的极点渐近给出结论。

**i)** $\Re s>1$ 的区域由 g) 无零点。$\Re s<0$ 时，以对称式把 $\Lambda(s)$ 移到 $\Re(1-s)>1$，那里非零，故零点就是 $1/\Gamma(s/2)$ 的单零点 $-2,-4,\ldots$。

**j)** 所给不等式应对左边第二、三项取模。用 Euler 乘积写其对数，每个素数及幂 $m$ 的分子为 $3+4\cos(mt\log p)+\cos(2mt\log p)=2(1+\cos(mt\log p))^2\ge0$。若 $t\ne0$ 且 $\zeta(1+it)=0$，则随 $\sigma\downarrow1$ 左边为 $O((\sigma-1)^{-3}(\sigma-1)^4)=O(\sigma-1)$，矛盾。

---
