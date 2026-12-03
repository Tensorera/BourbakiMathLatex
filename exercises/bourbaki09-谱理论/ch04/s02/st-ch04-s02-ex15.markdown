## 题面

除另有说明外，在本节的各习题中，E 表示一个复希尔伯特空间。

设 $G = (S, F, o, t, \iota)$ 是一个图（TA, II, p. 155 的定义 1）。我们假设 G 是连通的，S 是可数的，并且 S 至少有两个元素。对每个 $x \in S$ ，我们用 $v(x)$ 表示 G 的以 x 为端点的边的数目；我们有 $v(x) \geqslant 1$ 对所有 $x \in S$ 成立，并且假设 $v(x)$ 对所有 $x \in S$ 是有限的。对 S 中所有 x 与 y，我们用 $a(x, y)$ 表示 G 中以 x 与 y 为端点的箭的数目。我们假设 $a(x, y)$ 对所有 $(x, y) \in S^{2}$ 是有限的。

我们定义 S 上的测度 $\mu$ 如下：$\mu(\{x\}) = v(x)$ 对所有 $x \in S$ 成立。测度 $\mu$ 是正的。我们用 $\mathcal{F}(\mathrm{G})$ 表示 S 上取复值的函数所成的向量空间。我们用 $\widetilde{\mathrm{M}}_{\mathrm{G}}$ 表示 $\mathcal{F}(\mathrm{G})$ 的满足下式的自同态

$$
\widetilde {\mathrm{M}} _ {\mathrm{G}} (\varphi) (x) = \frac {1}{v (x)} \sum_ {y} a (x, y) \varphi (y),
$$

对所有 $\varphi\in\mathcal{F}(\mathrm{G})$ 及每个 $x\in\mathrm{S}$ 成立（“马尔可夫算子”）。

**a)** 自同态 $\widetilde{\mathrm{M}}_{\mathrm{G}}$ 通过向子空间的过渡诱导出 $\mathrm{M_G}$ ，即 $\mathrm{L}_{\mathbf{C}}^{2}(\mathrm{S},\mu)$ 的一个自同态。

**b)** 自同态 $M_{G}$ 是自伴的。它满足

$$
\langle \varphi | 1 - \mathrm{M} _ {\mathrm{G}} (\varphi) \rangle = \frac {1}{2} \sum_ {(x, y) \in \mathrm{S} ^ {2}} a (x, y) | \varphi (x) - \varphi (y) | ^ {2}
$$

$$
\langle \varphi | 1 + \mathrm{M} _ {\mathrm{G}} (\varphi) \rangle = \frac {1}{2} \sum_ {(x, y) \in \mathrm{S} ^ {2}} a (x, y) | \varphi (x) + \varphi (y) | ^ {2}
$$

对所有 $\varphi\in\mathrm{L}^{2}(\mathrm{S},\mu)$ 成立。此外，我们有 $-1\leqslant\mathrm{M}_{\mathrm{G}}\leqslant1$ 。

**c)** 设 $d \geqslant 1$ 是整数，并假设 G 是 $Z^{d}$ 相对于集合 $\{e_{i}\}$ 的凯莱图，其中 $(e_{i})$ 是 $Z^{d}$ 的典范基（TA, II, p. 221 的习题 7）。$\varrho(\mathrm{M}_{\mathrm{G}})$ （$M_{G}$ 的谱半径）等于 1。

$d$ ) 设 $d \geqslant 3$ 是整数。假设 G 是一棵 $d$ -正则的无限树（TA, II, p. 157），即其中每个顶点都有 $d$ 个邻点的无限树。设 $x_0$ 是 G 的一个固定顶点。对每个 $\lambda \in \mathbf{C}$ ，存在唯一的函数 $\varphi_{\lambda} \colon S \to \mathbf{C}$ ，使得 $\varphi_{\lambda}(x_0) = 1$ 且 $\widetilde{\mathrm{M}}_{\mathrm{G}}(\varphi_{\lambda}) = \lambda \varphi_{\lambda}$ 。此外，对每个 $x \in S$ ，$\varphi_{\lambda}$ 在 $x$ 处的值只依赖于 $x$ 到 $x_0$ 的距离（参见 TA, II, p. 222 的习题 10）。

**e)** $M_{G}$ 的谱是区间 $[-2\sqrt{d-1}/d, 2\sqrt{d-1}/d]$ （“凯斯滕定理”）。特别地，我们有 $\varrho(\mathrm{M}_{\mathrm{G}})=2\sqrt{d-1}/d$ 。

## 解答

a) 按无向图的邻接计数，$a(x,y)=a(y,x)$ 且 $\sum_y a(x,y)=v(x)$。由加权 Cauchy–Schwarz，$|M_G\varphi(x)|^2\le v(x)^{-1}\sum_y a(x,y)|\varphi(y)|^2$。乘 $v(x)$ 再求和，得 $\|M_G\varphi\|_2\le\|\varphi\|_2$。

b) 对称邻接因子给自伴性。展开两式右端平方，两项模平方的总和除以二等于 $\|\varphi\|^2$，混合项为 $\pm\langle\varphi,M_G\varphi\rangle$。两右端非负，故 $-1\le M_G\le1$。

c) 取大立方盒的指标函数并归一化。边界边数与盒中点数之比趋零，故 b) 给相应 Rayleigh 商趋于 1。结合 $\|M_G\|\le1$ 和自伴性，得谱半径 1。

d) 唯一性指依赖距离的解。写 $r_n$ 为距根 $n$ 的函数值，则 $r_0=1,r_1=\lambda$、$(d-1)r_{n+1}=d\lambda r_n-r_{n-1}$，递推确定唯一径向解。若不要求径向，原说法不成立：可给根的 $d$ 个邻点另选初值但使和仍为 $d\lambda$，再对每个非根顶点选其 $d-1$ 个子顶点的值使和为 $d\lambda$ 乘该点值减父顶点值，逐层得到不同解。

e) 将边朝一个树端定向，每个点有一父点、$d-1$ 个子点。对有限支撑函数，用 $2|ab|\le\sqrt{d-1}|a|^2+(d-1)^{-1/2}|b|^2$（$a$ 为子点、$b$ 为父点），逐边相加得邻接算子绝对二次型不超过 $2\sqrt{d-1}\sum|\varphi|^2$，故 Markov 谱包含于所列区间。反向在径向子空间以每一球面的归一化指标函数为基。乘 $d$ 后的矩阵在前两层间系数为 $\sqrt d$，其后相邻层系数恒为 $\sqrt{d-1}$。对任意 $\theta\in[0,\pi]$，在远离根的一段 $N$ 层取系数 $N^{-1/2}e^{ij\theta}$，其余为零。对谱参数 $2\sqrt{d-1}\cos\theta$，误差只在段端相邻处，范数为 $O(N^{-1/2})$，从而得到整个区间。

---
