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

设 $k \geqslant 1$ 是整数。我们用 $\lambda$ 表示 $R^{k}$ 上的 Lebesgue 测度。设 $(\mu_{n})_{n \in \mathbf{N}}$ 是 $R^{k}$ 上的一个概率测度序列，并设 $\mu$ 是 $R^{k}$ 上的一个概率测度。假设下列条件满足：

**(i)** $\mu$ 的 Fourier 变换属于 $\mathrm{L}^1 (\mathbf{R}^k)$；

**(ii)** 存在 $(\sigma_{n})$（在 $\mathrm{GL}(k,\mathbf{R})$ 中）使得像测度序列 $(\sigma_{n}(\mu_{n}))$ 窄收敛到 $\mu$；

**(iii)** 对每个正实数 $\tau$，用 $\varphi_{n,\tau}$ 表示由 $t \in \mathbf{R}^k$（满足 $\|^{t} \sigma_{n}(t) \| \leqslant \tau$ 者）组成的集的特征函数。我们有

$$
\lim _ {a \to + \infty} \sup _ {n \in \mathbf {N}} \int_ {\| t \| \geqslant a} | \widehat {\mu} _ {n} (^ {t} \sigma_ {n} (t)) | \varphi_ {n, \tau} (t) d t = 0.
$$

由习题 5，条件 (i) 蕴涵测度 $\mu$ 关于 Lebesgue 测度具有一个连续密度 $\psi$。我们记 $\alpha = \psi(0)$。$a)$ 设 $f \in \mathcal{C}_b(\mathbf{R}^k)$ 是一个可积函数，使得 $\widehat{f}$ 具有紧支集。我们有

$$
\lim _ {n \to + \infty} \frac {1}{| \det (\sigma_ {n}) |} \int_ {\mathbf {R} ^ {k}} f \mu_ {n} = \alpha \int_ {\mathbf {R} ^ {k}} f.
$$

（应用 Fourier 变换的转置公式。）

**b)** 前一问题的公式当 $f \in \mathcal{K}(\mathbf{R}^{k})$ 时成立。对每个有界可测子集 $B \subset R^{k}$（B 的边界关于 Lebesgue 测度可忽略），我们有

$$
\lim _ {n \to + \infty} \frac {1}{| \det (\sigma_ {n}) |} \mu_ {n} (\mathrm{B}) = \alpha \lambda (\mathrm{B}).
$$

（对每个函数 $f \in \mathcal{H}_{\mathbf{R}}(\mathbf{R}^k)$ 以及每个 $\varepsilon > 0$，存在可积函数 $f_1$ 与 $f_2$（其 Fourier 变换具有紧支集），使得 $f_1 \leqslant f \leqslant f_2$ 且 $\int (f_2 - f_1) \leqslant \varepsilon$。）

**c)** 假设 $\sigma_{n}^{-1}\to 0$（在型为 $(k,k)$ 的实矩阵所成的空间中）且存在连续函数 $\Phi \colon \mathbf{R}^k\to \mathbf{C}^*$ 使得

$$
\widehat {\mu} _ {n} \cdot \Phi^ {- 1} \cdot (\widehat {\mu} \circ {} ^ {t} \sigma_ {n} ^ {- 1}) ^ {- 1} \to 1
$$

（在 $R^{k}$ 的紧子集上一致）。则上述条件满足。

**d)** 取 k = 1。设 $\mu$ 是 R 上以 Lebesgue 测度为基底的概率测度，使得 R 的恒等函数 x 属于 $L^{2}(\nu)$，且 $\mu(x) = 0$。设 $\sigma \geqslant 0$ 使得 $\sigma^{2} = \mu(x^{2})$。我们假设 $\sigma > 0$。对每个整数 $n \geqslant 1$，设 $\mu^{n}$ 是 $\mu$ 的 n 次卷积幂。对每个有界可测子集 $B \subset R$（其边界关于 Lebesgue 测度的测度为零），我们有

$$
\lim _ {n \rightarrow + \infty} \sigma \sqrt {n} \mu^ {n} (\mathrm{B}) = \frac {1}{2 \sqrt {\pi}} \lambda (\mathrm{B})
$$

（“基本局部极限定理”）。

## 解答

采用 $\widehat f(t)=\int f(x)e^{-2\pi i x\cdot t}dx$，并令 $A_n={}^{t}\sigma_n$。

**(a)** Fourier 反演后与 $\mu_n$ 配对，再令 $s=A_n t$，得
$$
\frac{1}{|\det\sigma_n|}\int f\,d\mu_n
=\int \widehat f(A_n t)\widehat\mu_n(-A_n t)\,dt.
$$
反演适用，因为 $\widehat f$ 连续有紧支集。由 (ii) 得 $\widehat\mu_n(A_n t)\to\widehat\mu(t)$。要取极限还需要 $\widehat f(A_n t)\to\widehat f(0)$，而仅有 (i)–(iii) 未必使 $\sigma_n\to0$。例如 $\sigma_n=I$、$\mu_n=\mu$ 取固定 Gauss 律时，三条件都成立，所给结论却变成 $\int f\,d\mu=\psi(0)\int f$，对一般 $f$ 不成立。补上 $\sigma_n\to0$ 后，固定球上由支配收敛可取极限；球外由 (iii) 且 $\operatorname{supp}\widehat f\subset\{\|s\|\le\tau\}$ 一致控制。再用 (i) 和反演，极限即 $\widehat f(0)\psi(0)$。

**(b)** 以下沿用 (a) 补上的假设。取非负 Schwartz 函数 $K$，积分为一，且 Fourier 支集紧，例如取一个非零紧支集光滑函数的逆变换的模平方后归一化。写 $K_M(x)=M^kK(Mx)$。令
$$
\Theta(x)=\prod_{j=1}^k\bigl[\operatorname{sinc}^2(x_j)+\operatorname{sinc}^2(x_j-1/2)\bigr],
\quad \operatorname{sinc}(u)=\frac{\sin\pi u}{\pi u}.
$$
它正、可积、Fourier 支集紧，且 $\Theta(x)\ge c(1+\|x\|)^{-2k}$，因为每个一维因子的两个分子平方之和为一。对实值 $f\in\mathcal K$，$f*K_M$ 在固定球上一致趋 $f$。在一个大于 $\operatorname{supp} f$ 的固定球之外，由 $K$ 的快速衰减，对 $N>2k$ 有 $|f*K_M(x)|\le C_N M^{k-N}(1+\|x\|)^{-N}$。因此 $|(f*K_M)(x)-f(x)|\le\delta\Theta(x)$ 在充分大的 $M$ 时对所有 $x$ 成立。取 $f*K_M\pm\delta\Theta$ 作上下夹逼，用 (a) 后令 $\delta\to0$。对有界 $B$ 且边界可忽略，用连续紧支函数从 $\operatorname{int}B$ 内逼近并在 $\overline B$ 外逼近 $1_B$，使积分差趋零，得到测度公式。

**(c)** 与前两问使用的缩放方向一致的版本是 $\sigma_n\to0$，并且在原变量 $s$ 的紧集上有
$$
\widehat\mu_n(s)=\Phi(s)\widehat\mu(A_n^{-1}s)(1+r_n(s)),
\qquad \sup_K|r_n|\to0.
$$
这样的乘法写法也允许 $\widehat\mu$ 有零点。由 $s=0$ 知 $\Phi(0)=1$，代 $s=A_n t$ 得点态收敛到 $\widehat\mu(t)$，由特征函数连续性定理得 (ii)。在 $\|A_nt\|\le\tau$ 上，等式使 $\lvert\widehat\mu_n(A_nt)\rvert\le C_\tau|\widehat\mu(t)|$ 对充分大的 $n$ 成立，给出 (iii)；有限多个其余 $n$ 的积分域本身有界。原 (c) 印出的 $\sigma_n^{-1}\to0$ 无法推出 (ii)。在 $k=1$ 取 $\mu$ 为标准 Gauss，$\sigma_n=n$，$\mu_n=\delta_0$，$\Phi=1$。此时 $\widehat\mu_n(s)/\widehat\mu(s/n)\to1$ 在紧集上一致，但 $(\sigma_n)_*\mu_n=\delta_0$ 不趋于 Gauss 律。

**(d)** 正确常数为 $1/\sqrt{2\pi}$，例如对 Gauss 律卷积可直接核实。设单次概率为 $\nu$，取 $\mu_n=\nu^{*n}$、$\sigma_n=1/(\sigma\sqrt n)$。第 40 题给标准 Gauss 极限，故 (i)、(ii) 成立。记 $\chi=\widehat\nu$。二阶矩和非零方差给 $|\chi(s)|\le e^{-c s^2}$ 在 $|s|\le\eta$，而密度保证 $|\chi(s)|<1$ 对每个 $s\ne0$，因为等号将使 $e^{-2\pi isx}$ 在其分布下几乎处处为常数。固定 $\tau$，在 $\eta\le|s|\le\tau$ 上有 $|\chi|\le r<1$。于是 $|t|\le\eta\sigma\sqrt n$ 部分受 $e^{-ct^2/\sigma^2}$ 控制，剩余部分积分至多 $2\tau\sigma\sqrt n\,r^n$，而与 $|t|\ge a$ 相交时必有 $n\ge(a/(\tau\sigma))^2$。这证明 (iii)，故 (b) 给出结论，$\alpha$ 是标准 Gauss 密度在零点的值。

---
