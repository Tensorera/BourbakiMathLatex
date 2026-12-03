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

设 $\nu \in \mathcal{P}(\mathbf{R})$ 是 $\mathbf{R}$ 上的一个概率测度。$\nu$ 的特征函数是函数 $\varphi_{\nu}$（从 $\mathbf{R}$ 到 $\mathbf{C}$ 中的），它满足

$$
\varphi_ {\nu} (x) = \int_ {\mathbf {R}} e ^ {i t x} d \nu (t)
$$

（对所有 $x \in R$）。

**a)** 对 $\nu_{1},\nu_{2}$（在 $\mathcal{P}(\mathbf{R})$ 中），有 $\nu_{1} = \nu_{2}$，当且仅当 $\varphi_{\nu_1} = \varphi_{\nu_2}$

**b)** 对 $\nu_{1},\nu_{2}$（在 $\mathcal{P}(\mathbf{R})$ 中），有 $\nu_{1}*\nu_{2}\in \mathcal{P}(\mathbf{R})$ 且 $\varphi_{\nu_1*\nu_2} = \varphi_{\nu_1}\varphi_{\nu_2}$。

**c)** 设 $\nu \in \mathcal{P}(\mathbf{R})$。函数 $\varphi_{\nu}$ 在 $\mathbf{R}$ 上有界且一致连续。

$d)$ 设 $\nu \in \mathcal{P}(\mathbf{R})$。对所有实数 $a < b$，有

$$
\nu (] a, b [) + \frac {1}{2} \nu (\{a, b \}) = \lim _ {\mathrm{T} \rightarrow + \infty} \frac {1}{2 \mathrm{T}} \int_ {- \mathrm{T}} ^ {\mathrm{T}} \varphi_ {\nu} (x) \frac {e ^ {- i x a} - e ^ {- i x b}}{i x} d x,
$$

从而特别地，该极限总存在。此外，对每个 T > 0，我们有

$$
\nu ([ - 2 \mathrm{T} ^ {- 1}, 2 \mathrm{T} ^ {- 1} ]) \leqslant \frac {1}{\mathrm{T}} \int_ {- \mathrm{T}} ^ {\mathrm{T}} \left(1 - \mathcal {R} (\varphi_ {\nu} (x))\right) d x.
$$

**e)** 设 $(\nu_{n})_{n\in\mathbf{N}}$ 是 R 上的一个概率测度序列，它窄收敛（INT，IX，第 59 页，定义 1）到一个测度 $\nu$；则 $\nu\in\mathcal{P}(\mathbf{R})$，且 $\varphi_{\nu_{n}}(x)$ 收敛到 $\varphi_{\nu}(x)$（对所有 $x\in R$）。

设 $(\nu_{n})_{n\in\mathbf{N}}$ 是 R 上的一个概率测度序列。假设对每个 $x\in\mathbf{R}$，序列 $(\varphi_{\nu_{n}}(x))_{n}$ 收敛到一个复数 $\varphi(x)$，且函数 $x\mapsto\varphi(x)$ 在 0 处连续。

**f)** 设 $\varepsilon > 0$。存在 $a > 0$ 使得

$$
\nu_ {n} ([ - a, a ]) \geqslant 1 - \varepsilon
$$

（对每个整数 $n \in N$）。

**g)** 序列 $(\nu_{n})$ 关于窄拓扑是相对紧的。

**h)** 序列 $(\nu_{n})$ 窄收敛到一个概率测度 $\nu$（其特征函数为 $\varphi$）（“P. Lévy 连续性定理”）。

**i)** 存在 R 上的概率测度序列 $(\nu_{n})$，不紧收敛到任何概率测度，使得 $\varphi_{\nu_{n}}(x)$ 对所有 $x \in R$ 收敛。

## 解答

**(a)** 有限测度的 Fourier 变换唯一，且用 $e^{itx}$ 只改变标准 Fourier 参数的符号及尺度。也可对 Schwartz 函数反演后与测度配对，得到两测度在所有 Schwartz 函数上的积分一致，再用测试函数的稠密性得到相等。

**(b)** 卷积是 $\nu_1\otimes\nu_2$ 在相加映射下的像，故总质量为一；由 Fubini，特征函数为两者之积。

**(c)** 有 $|\varphi_\nu(x)|\le1$，且
$$
|\varphi_\nu(x+h)-\varphi_\nu(x)|\le\int|e^{ith}-1|\,d\nu(t)\longrightarrow0
$$
由支配收敛，右边与 $x$ 无关。

**(d)** 印出的第一式应将 $1/(2T)$ 改为 $1/(2\pi)$；原被积函数为 $O(1/|x|)$，所以原右端恒趋零。第二式左边应为 $\nu(\mathbb R\setminus[-2/T,2/T])$，取 $\nu=\delta_0$ 即知原式不成立。第一条修正公式来自 Fubini：用 $1/(2\pi)$ 后，在 $\nu(dt)$ 下的积分核是
$$
\frac1\pi\left[\int_0^{T(t-a)}\frac{\sin u}{u}\,du-\int_0^{T(t-b)}\frac{\sin u}{u}\,du\right].
$$
Dirichlet 积分的截断一致有界，极限为 $\pi/2$（正端）及 $-\pi/2$（负端），故由支配收敛得到区间内权重 $1$、端点权重 $1/2$。另一方面
$$
\frac1T\int_{-T}^T(1-\operatorname{Re}\varphi_\nu(x))\,dx
=2\int \left(1-\frac{\sin(Tt)}{Tt}\right)\,d\nu(t),
$$
而 $\lvert t\rvert>2/T$ 时括号至少为 $1/2$，故得到修正后的尾界。

**(e)** 用恒等于一的函数检验，总质量仍为一；用有界连续函数 $t\mapsto e^{itx}$ 检验，就得到点态收敛。

**(f)** 由 $\varphi(0)=1$ 及在零点的连续性，取小的 $T>0$ 使 $\frac1T\int_{-T}^T(1-\operatorname{Re}\varphi(x))dx<\varepsilon/2$。由支配收敛及 (d) 的尾界，充分大的 $n$ 有 $\nu_n([-2/T,2/T])\ge1-\varepsilon$。扩大区间可同时覆盖有限多个其余 $n$ 的所需质量。

**(g)** 可从任一子列在 $C_0(\mathbb R)^*$ 的单位球中抽取弱星收敛子列，因为该球弱星紧，且 $C_0(\mathbb R)$ 可分。正性在极限中保持。由 (f) 用等于一于相应区间上的紧支集截断，极限的质量为一，且这些截断将 $C_0$ 测试的收敛延拓到所有有界连续测试。因此整个序列相对窄紧。

**(h)** 由 (e)，任一子列极限的特征函数均为 $\varphi$，而 (a) 给唯一性，故整个序列窄收敛。

**(i)** 取 $[-n,n]$ 上的均匀概率测度，特征函数为 $\sin(nx)/(nx)$，点态极限在零点为 $1$、其余处为 $0$。它不连续，而概率测度的特征函数总连续，故无概率测度的窄极限。

---
