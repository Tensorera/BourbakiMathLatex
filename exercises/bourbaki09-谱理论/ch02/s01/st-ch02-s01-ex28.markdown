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

**a)** 设 $\delta > 0$ 是实数。不存在可积、非零且具有紧支集的函数 $f: \mathbf{R} \to \mathbf{C}$，使得 $\widehat{f}(y) = \mathrm{O}(\exp(-\delta|y|))$（当 $|y| \to +\infty$ 时）（特别地，不存在使 $\widehat{f}$ 也具有紧支集的这种函数。）

**b)** 设 $(\varrho_{n})_{n\geqslant1}$ 是一个严格正实数组成的可和序列。乘积

$$
g (x) = \prod_ {n \geqslant 1} \frac {\sin (\varrho_ {n} x)}{\varrho_ {n} x},
$$

（在 x = 0 处定义为等于 1）在 R 的每个紧子集上绝对且一致收敛。它定义了一个连续、非零、偶的函数，使得 $g \in \mathrm{L}^{1}(\mathbf{R})$。

**c)** 设 $\varrho$ 是级数 $\sum \varrho_{n}$ 的和。$g$ 的 Fourier 变换的支集含于 $[- \varrho, \varrho]$。

$d)$ 设 $r > 0$ 是实数。设 $\delta: \mathbf{R}_{+} \to \mathbf{R}_{+}^{*}$ 是一个递减函数，满足 $\delta(y) \to 0$（当 $y \to +\infty$ 时）；$y \mapsto \delta(y)/y$ 关于 Lebesgue 测度在 $[1, +\infty[$ 上可积；且 $y\delta(y) \to +\infty$（当 $y \to +\infty$ 时）。存在连续函数 $f \in \mathrm{L}^{1}(\mathbf{R})$，其紧支集含于 $[-r, r]$，使得

$$
\widehat {f} (y) = \mathrm{O} (\exp (- \delta (| y |) | y |))
$$

当 $|y| \to +\infty$ 时（首先证明存在一个由严格正实数组成的递减可和序列 $(\varrho_n)$，使得 $\varrho \leqslant r$ 且 $\varrho_n \geqslant e\delta(n)n^{-1}$（对所有充分大的 $n$）。）

## 解答

**a)** 衰减假定使 Fourier 反演积分在 $|\operatorname{Im}z|<\delta/(2\pi)$ 内全纯，实轴上几乎处处等于 $f$。紧支性使这个连续代表在一个实开区间恒零，由恒等定理处处为零。

**b)** 对有界 $x$，各因子与 $1$ 的差是 $O(\rho_n^2x^2)$，可和，故乘积在紧集正常收敛。$g(0)=1$ 且各因子偶。每项模至多 $1$，前两个因子给整体一个 $O((1+|x|)^{-2})$ 的上界，故可积，有限乘积还以同一控制函数在 $L^1$ 收敛。

**c)** 在 $\exp(-2\pi ixy)$ 归一化下，单个因子是区间 $[-\rho_n/(2\pi),\rho_n/(2\pi)]$ 上均匀概率密度的反变换。因此有限乘积的变换是这些密度的卷积，支集在相应区间和内。由 b) 的 $L^1$ 收敛，变换一致收敛，极限支集含于 $[-\rho/(2\pi),\rho/(2\pi)]$，并因而含于题面区间。

**d)** 对 $n\ge N$ 置 $\rho_n=e\delta(n)/n$，前 $N-1$ 项取 $\rho_N$。递减性与可积条件保证尾和趋零，前段之和至多 $e\delta(N)\to0$，故可选 $N$ 使总和不超过 $r$。令 $m=\lfloor |y|\delta(|y|)\rfloor$，则大 $|y|$ 时 $N\le m\le|y|$，并且对 $N\le n\le m$ 有 $\rho_n|y|\ge e|y|\delta(|y|)/n\ge e$。由递减性同样适用于更小的 $n$，故前 $m$ 个因子各至多 $e^{-1}$，而其余至多 $1$，得到 $|g(y)|\le e^{-m}$. 取 $f=\mathcal F^{-1}g$；由 c) 及偶性，它连续、支集在 $[-r,r]$ 内，且 $\widehat f=g$。

---
