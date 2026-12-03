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

对每个紧交换群 G，我们用 $\mu_{G}$ 表示 G 上的规范化 Haar 测度。

**a)** 设 G 是一个紧交换群。设 $(\nu_{n})_{n\in\mathbf{N}}$ 是 G 上的一个测度序列，满足 $\nu_{n}(\mathrm{G})=1$（对每个 n）。则 $(\nu_{n})$ 淡收敛于 $\mu_{G}$，当且仅当 $\nu_{n}(\widehat{x})$ 收敛到 0（对 G 的每个特征标 $\widehat{x}\neq1$）（“Weyl 一致分布判据”）。

**b)** 设 $r \geqslant 1$ 是一个整数，并设 $x = (x_{1}, \ldots, x_{r}) \in \mathbf{T}^{r}$。对 $n \geqslant 0$，我们用 $\nu_{n}$ 表示 $T^{r}$ 上满足下式的测度：

$$
\nu_ {n} (f) = \frac {1}{n} \sum_ {k = 0} ^ {n - 1} f (k x)
$$

（对 $f \in \mathcal{C}(\mathbf{T}^r)$）。序列 $(\nu_n)$ 淡收敛到规范化 Haar 测度 $\mu_{\mathrm{H}}$，其中 H 是 $\mathbf{T}^r$ 中集合 $\{kx \mid k \in \mathbf{Z}\}$ 的闭包。

**c)** 设 $y_{i}$ 为实数，使得 $x_{i}$ 是 $y_{i}$ 的类。若族 $(1, y_{1}, \ldots, y_{n})$ 在 Q 上线性无关，则我们有 H = T $^{r}$（“Kronecker 定理”。）

$d)$ 设 P 为素数所成的集，并设 $\mathrm{G} = \mathbf{U}^{\mathrm{P}}$。对每个实数 $\mathrm{T} > 0$，用 $\lambda_{\mathrm{T}}$ 表示测度 $\mathrm{T}^{-1}\lambda$（在 $[0,\mathrm{T}]$ 上），其中 $\lambda$ 是 $\mathbf{R}$ 上的 Lebesgue 测度。用 $\nu_{\mathrm{T}}$ 表示 $\lambda_{\mathrm{T}}$ 在连续映射 $t\mapsto (p^{it})_{p\in \mathrm{P}}$（从 $[0,\mathrm{T}]$ 到 G 中的）下的像测度。当 $\mathrm{T}\to +\infty$ 时，族 $(\nu_{\mathrm{T}})$ 淡收敛于 $\mu_{\mathrm{G}}$。

## 解答

**a)** 必要性直接。充分性需 $\sup_n\|\nu_n\|<\infty$，正的概率测度自然满足。此时用特征标有限和在 $C(G)$ 中的一致稠密性，从逐个特征标收敛推得所有连续函数对偶收敛。如果只假定总质量 $1$，命题失败：在 $\mathbf T$ 取 $d\nu_n(x)=(1+n e^{2\pi inx})dx$，每个固定非平凡频率最终为零，但总变差至少 $n-1$，由一致有界原理不能弱星收敛。

**b)** 取 $n\ge1$。在 $H=\overline{\mathbf Zx}$ 上看这些概率测度，非平凡 $\chi$ 必满足 $\chi(x)\ne1$，否则在稠密子群上平凡。故平均 $n^{-1}\sum_{k=0}^{n-1}\chi(x)^k\to0$，a) 给在 $H$ 上弱收敛，推到环面即得。

**c)** $H^\perp=\{m\in\mathbf Z^r:\sum_i m_i y_i\in\mathbf Z\}$。有理线性独立性使其为零，由双零化子性质得 $H=\mathbf T^r$。

**d)** $\mathbf U^{\mathbf P}$ 的每个特征标只涉及有限个素数，写为 $\prod_p z_p^{m_p}$。在流上的值是 $e^{it\alpha}$，$\alpha=\sum_p m_p\log p$。由素因数分解，非平凡时 $\alpha\ne0$，于是平均为 $(e^{iT\alpha}-1)/(iT\alpha)\to0$。用 a) 的同一证明对 $T$ 取极限即可。

---
