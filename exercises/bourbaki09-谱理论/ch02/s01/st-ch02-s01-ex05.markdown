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

设 $\mu \in \mathcal{M}^1 (\mathrm{G})$。假设 $\mathcal{F}(\mu)\in \mathrm{L}^1 (\widehat{\mathrm{G}})$。则 $\mu$ 是以 G 上的 Haar 测度为基的测度（INT，V，§5，第 2 节，定义 2），并且关于它具有一个连续密度。（利用 II，第 211 页命题 8 的滤子基 $\mathfrak{B}$。证明对淡拓扑有 $\lim_{\varphi ,\mathfrak{B}}\varphi *\mu = \mu$，且当 $\varphi$ 属于 $\mathfrak{B}$ 的一个元素时，有 $\mathcal{F}(\varphi *\mu) = \mathcal{F}(\varphi)\mathcal{F}(\mu)$；但 $\mathcal{F}(\mu)\in \mathrm{L}^1 (\widehat{\mathrm{G}})$，故 $\varphi *\mu = \overline{\mathcal{F}} (\mathcal{F}(\varphi *\mu))$ 趋于 $\overline{\mathcal{F}} (\mathcal{F}(\mu))$（在 $\mathcal{C}_0(\mathrm{G})$ 中）。于是 $d\mu (x) = f(x)dx$，其中 $f = \overline{\mathcal{F}} (\mathcal{F}(\mu))$。

## 解答

取第 211 页的正、质量为 $1$ 的连续紧支集近似单位 $\varphi$，使支集收缩到单位元。对 $u\in\mathcal K(G)$，$\check\varphi*u\to u$ 一致，故 $\varphi*\mu\to\mu$ 淡收敛。由 Fubini，
$$
\widehat{\varphi*\mu}=\widehat\varphi\,\widehat\mu .
$$
又 $\lvert\widehat\varphi\rvert\le1$ 且在每个频点趋于 $1$，所以 $\widehat{\varphi*\mu}\to\widehat\mu$ 在 $L^1$ 中成立（也可先截到紧集，在紧集上一致收敛）。反演给出 $\varphi*\mu=\check{\widehat{\varphi*\mu}}$，并在 $C_0$ 范数趋于 $f=\check{\widehat\mu}$。比较淡极限得 $d\mu=f\,dx$。

---
