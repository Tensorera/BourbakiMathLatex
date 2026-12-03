## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

设 $f \in \mathrm{L}^{\infty}(\mathrm{G})$。我们称 $f$ 满足谱综合条件，如果它属于 $\mathrm{Y}(\mathrm{A}(\mathrm{W}_f))$，其中 $\mathrm{W}_f$ 是 $\mathrm{L}^{\infty}(\mathrm{G})$ 中包含 $f$ 的所有平移不变弱闭子空间的交。

**a)** 设 $\mu \in \mathcal{M}^1 (\widehat{\mathrm{G}})$ 且 $f = \overline{\mathcal{F}}_{\widehat{\mathrm{G}}}(\mu)\in \mathrm{L}^{\infty}(\mathrm{G})$。则 $\mathrm{A}(\mathrm{W}_f)$ 是 $\mu$ 的支集。此外，$f$ 满足谱综合条件。

**b)** 若 G 是离散的，则每个函数 $f \in \mathrm{L}^{2}(\mathrm{G})$ 都满足谱综合条件。

## 解答

采用题中的逆 Fourier 约定，写 $f(x)=\int_{\widehat G}\chi(x)\,d\mu(\chi)$，并以 $\mathcal F_+u(\chi)=\int_G u(x)\chi(x)\,dx$ 与特征标配对。

**a)** 设 $E=\operatorname{supp}\mu$。若 $u\in L^1(G)$ 且 $\mathcal F_+u$ 在 $E$ 上为零，则由 Fubini 有 $\langle u,f\rangle=\int_E\mathcal F_+u\,d\mu=0$。由 II.258 页的双极等式，$f\in Y(E)$，故 $W_f\subset Y(E)$、$A(W_f)\subset E$。

若 $u\in W_f^\perp$，$u$ 消灭 $f$ 的所有平移。Fubini 表明这恰好使测度 $(\mathcal F_+u)\mu$ 的逆 Fourier 变换处处为零。由唯一性，$(\mathcal F_+u)\mu=0$。$\mathcal F_+u$ 连续，故在 $\operatorname{supp}\mu$ 上恒为零。反过来，上述消失条件也使 $u$ 消灭所有平移。于是 $W_f^\perp=\{u:\mathcal F_+u|_E=0\}=Y(E)^\perp$，得 $W_f=Y(E)$ 和 $A(W_f)=E$。特别地 $f$ 满足谱综合条件。

**b)** 当 $G$ 离散且取计数测度，$\ell^2(G)\subset\ell^\infty(G)$。其对偶群紧，取归一化 Haar 测度 $m$。由 Plancherel，$f$ 是某个 $v\in L^2(\widehat G,m)$ 的逆 Fourier 变换。因 $m$ 有限，$v\in L^1$，故 $\mu=v\,m$ 是有限测度。此逆变换的回代在 $L^2(G)$ 中成立，在离散群上即逐点成立。由 a) 得结论。

---
