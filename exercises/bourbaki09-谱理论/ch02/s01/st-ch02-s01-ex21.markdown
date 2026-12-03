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

设 H 是 G 的闭子群，f 是 L¹(G) 中使 $\mathcal{F}(f)$ 在 H⊥ 上为零的元素。设 $\varepsilon > 0$。存在集中在 H 上的测度 $\mu \in \mathcal{M}^1(G)$ 使得 $\| \mu \| \leqslant 2$、$\| f * \mu \| \leqslant \varepsilon$，且使 $\mathcal{F}(\mu) = 1$ 在 H⊥ 的一个邻域内等于 1。

## 解答

令 $Q:L^1(G)\to L^1(G/H)$ 是沿 $H$ 积分的映射，使用 Weil 公式选择商测度，则 $\widehat{Qf}=\widehat f|_{H^\perp}$，故 $Qf=0$。

$\ker Q$ 是诸平移差 $\tau_hu-u$（$h\in H$、$u\in L^1(G)$）的闭线性张成。一个消去这些差的 $L^\infty(G)$ 函数对每个 $H$ 平移在 $L^\infty$ 中不变；用 $L^1$ 连续紧支集近似单位对它正则化，得到逐点 $H$ 不变的有界连续函数，故每个正则化经 $G/H$ 因子分解，并由 Weil 公式消去 $\ker Q$。它们弱星趋回原函数，再由 Hahn–Banach 得张成断言。

在 $\widehat H$ 取小的紧单位邻域 $C$，再取紧单位邻域 $W$，使 $D=C+W$ 且 $m(D)\le4m(C)$。这是由外正则性和紧集适当缩小 $W$ 得到的。令 $a,b$ 分别为 $1_C,1_D$ 的逆 Plancherel 变换，令 $d\mu=a\bar b\,dh/m(C)$。则 $\|\mu\|\le\sqrt{m(D)/m(C)}\le2$，且 $\widehat\mu(\eta)=m(C\cap(D+\eta))/m(C)=1$ 于 $-W$。对任何固定 $h_0\in H$，取 $C,W$ 充分小，就有 $\|\tau_{h_0}\mu-\mu\|\to0$：用乘积差公式、Cauchy–Schwarz、Plancherel 估计两个因子的平移差，例如 $\|\tau_{h_0}a-a\|_2\le \sqrt{m(C)}\sup_{\eta\in C}|\eta(h_0)-1|$。因此与每个平移差卷积趋于零，再用一致范数界及闭张成，得到 $\|f*\mu\|_1\le\varepsilon$ 可达。把 $\mu$ 推入 $G$ 后，其变换由限制 $\widehat G\to\widehat H$ 拉回，故在 $H^\perp$ 的邻域恒为 $1$。

---
