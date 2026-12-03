## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

设 $g: R \rightarrow C$ 为连续函数，满足：

$$
\sum_ {n = - \infty} ^ {+ \infty} \sup _ {n \leqslant t \leqslant n + 1} | g (t) | <   + \infty .
$$

**a)** 我们有 $g \in \mathrm{L}^{1}(\mathbf{R})$。

**b)** 设 g 的积分为 1 且 $\mathcal{F}(g)$ 不取零值。设 $\mu$ 为 R 上的复测度，使得 $|\mu|([x,x+1])$ 当 x 取遍 R 时是有界的。若 $(g*\mu)(x)$ 趋于 $\ell$（当 x 趋于 $+\infty$），则对每个满足下述条件的连续函数 $h:R\to C$

$$
\sum_ {n = - \infty} ^ {+ \infty} \sup _ {n \leqslant t \leqslant n + 1} | h (t) | <   + \infty ,
$$

（积分为 1），$(h * \mu)(x)$ 当 $x$ 趋于 $+\infty$ 时的极限等于 $\ell$。（证明 $h * \mu$ 是缓变的，并且 $(g * (h * \mu))(x)$ 趋于 $\ell$（当 $x$ 趋于 $+\infty$）。）

## 解答

记 $\|h\|_W=\sum_{n\in\mathbf Z}\sup_{[n,n+1]}|h|$。

**a)** 对每个单位长度区间以其上确界估计积分，求和得 $\|g\|_1\le\|g\|_W<\infty$。

**b)** 置 $M=\sup_x|\mu|([x,x+1])$。按 $x-t\in[n,n+1)$ 划分积分可得 $|(h*\mu)(x)|\le M\|h\|_W$。对任一连续且 $\|h\|_W<\infty$ 的 $h$，有 $\|h(\,\cdot+s)-h\|_W\to0$ 当 $s\to0$。证明时先取有限多个相邻区间，以紧集上的一致连续控制其和。其余区间在 $|s|<1$ 时各自仅移至相邻区间，故靠 $\|h\|_W$ 的尾部一致控制。于是 $h*\mu$ 一致连续，特别地缓变。

同样 $g*\mu$ 有界。Fubini 可用于 $g*(h*\mu)$，因为 $\int|h(x-y-t)|\,d|\mu|(t)$ 由 $M\|h\|_W$ 一致控制，外积分为 $L^1$。同理可交换至 $h*(g*\mu)$。由有界性、假设和支配收敛，$(h*(g*\mu))(x)\to\ell\int h=\ell$。对有界缓变函数 $h*\mu$ 及核 $g$ 应用 Wiener 的 Tauber 定理 II.253 页推论 2 b)，得 $(h*\mu)(x)\to\ell$。

---
