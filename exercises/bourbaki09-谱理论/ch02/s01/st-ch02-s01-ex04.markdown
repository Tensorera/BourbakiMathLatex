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

**a)** 设 $\alpha > 0$、$h > 0$，并设 $f: \mathbf{R} \to \mathbf{R}$ 是在区间 $[- \alpha, \alpha[$ 之外为零、在 $[- \alpha, 0]$ 与 $[0, \alpha]$ 上线性、在 0 处等于 $h$ 的连续函数。我们有：

$$
\mathcal {F} (f) (t) = \frac {h}{\alpha \pi^ {2}} \frac {\sin^ {2} (\pi \alpha t)}{t ^ {2}}
$$

对 $t \in R^{*}$ 成立。

**b)** 设 $\mathbf{N} \in \mathbf{N}$。置 $g(x) = \sum_{n=-\mathbf{N}}^{\mathbf{N}} f(x + n)$。则：

$$
\mathcal {F} (g) (t) = \frac {h}{\alpha \pi^ {2}} \frac {\sin^ {2} (\pi \alpha t)}{t ^ {2}} \frac {\sin ((2 N + 1) \pi t)}{\sin (\pi t)}
$$

对 $t\in \mathbf{R}^*$

**c)** 我们选取序列 $(\alpha_{i})_{i\geqslant1}$、$(h_{i})_{\geqslant1}$、$(\mathrm{N}_{i})_{i\geqslant1}$，从而对每个整数 i，得到一个按 b) 的程序构造的函数 $g_{i}$。若 $\sum_{i} h_{i} < +\infty$，则级数 $\sum_{i} g_{i}$ 一致收敛到 R 上的一个连续函数 G。

**d)** 若

$$
\sum_ {i} \alpha_ {i} h _ {i} \mathrm{N} _ {i} <   + \infty , \quad \sum_ {i} \frac {h _ {i}}{\alpha_ {i}} \log \mathrm{N} _ {i} <   + \infty , \quad \sum_ {i} h _ {i} \mathrm{N} _ {i} = + \infty ,
$$

则 G 与 $\mathcal{F}(\mathrm{G})$ 在 $\mathbf{R}$ 上可积，但

$$
\sum_ {n = - \infty} ^ {+ \infty} \mathrm{G} (n) = + \infty .
$$

证明存在这类序列的例子。

## 解答

**a)** $f=(h/\alpha)\mathbf1_{[-\alpha/2,\alpha/2]}*\mathbf1_{[-\alpha/2,\alpha/2]}$，变换后为 $(h/\alpha)(\sin(\pi\alpha t)/(\pi t))^2$，在 $t=0$ 的值为 $h\alpha$。

**b)** 平移引入因子 $e^{2\pi int}$。从 $-N$ 到 $N$ 求和即 $D_N(t)=\sin((2N+1)\pi t)/\sin(\pi t)$。整数点上的商连续取值 $2N+1$。

**c)** 在 $\sup_i\alpha_i<\infty$ 时，每点至多有 $2\alpha_i+1$ 个非零项，故 $\sum_i\|g_i\|_\infty<\infty$。若不控制宽度，原命题有反例。有 $h_i=2^{-i},\alpha_i=2^{2i},N_i=\alpha_i/2$ 时，$g_i(0)\ge h_i(2N_i+1)/2$。

**d)** $\log N_i$ 有意义须 $N_i\ge1$。由 $\|g_i\|_1=h_i\alpha_i(2N_i+1)$ 得 $L^1$ 收敛。对 $N\ge2$，
$$
\int_{-1/2}^{1/2}|D_N(t)|\,dt\le C(1+\log N)
$$
由 $|D_N(t)|\le\min(2N+1,C/|t|)$ 积分得到。对 $\alpha\le1$，$\sin^2(\pi\alpha t)/t^2$ 在 $[k-1/2,k+1/2]$ 上至多 $C/(1+k^2)$，故 $\|\widehat g\|_1\le C(h/\alpha)\log N$。若 $\alpha>1$，直接用 $|D_N|\le2N+1$ 及 $\|\widehat f\|_1=h$ 得 $\|\widehat g\|_1\le C h\alpha N$。$N=1$ 的项用 $\|\widehat g\|_1\le3h$ 和 c) 的 $\sum h_i<\infty$。因此 $\widehat G$ 可积。即使 $\alpha_i$ 无界，大宽度项的一致收敛仍由 $\|g_i\|_\infty\le h_i(2N_i+1)\le 3h_i\alpha_i N_i$ 保证。由于 $g_i(n)\ge h_i$ 在 $|n|\le N_i$，Tonelli 定理给出 $\sum_nG(n)\ge\sum_i(2N_i+1)h_i=\infty$。例如可取 $\alpha_i=2^{-i}$、$N_i=2^{3i}$、$h_i=2^{-3i}$。

---
