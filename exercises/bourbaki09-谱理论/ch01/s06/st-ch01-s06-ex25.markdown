## 题面

设 G 为群。用 C[G] 表示 G 在 C 上的群代数。它是 Hilbert 空间 $\ell^{2}(\mathrm{G})$ 的一个子空间。对 G 中的 g，用 [g] 表示 C[G] 中对应于 g 的元素。诸 [g]（对 $g \in G$）构成 $\ell^{2}(G)$ 的一个标准正交基，且 C[G] 在 $\ell^{2}(G)$ 中稠密。

**a)** 映射

$$
\sum_ {g} \alpha_ {g} [ g ] \mapsto \sum_ {g} \overline {{\alpha}} _ {g} [ g ^ {- 1} ]
$$

是 $\mathbf{C}[\mathrm{G}]$ 上的一个对合。

**b)** 对 $g \in G$，设 $\pi(g)$ 为 C$x \mapsto gx$[{G}]{ 的映射 }。把 g 对应到 $\pi(g)$ 的映射可延拓为从 C[G] 到 $\mathcal{L}(\ell^{2}(G))$ 中的一个连续单射对合代数态射。

用 $\operatorname{Stell}_{r}(\mathbf{G})$ 记在 $\mathcal{L}(\ell^{2}(\mathbf{G}))$ 中映射 $\pi$ 的像的闭包，称之为 G 的约化 C*-代数。它是一个 C*-代数。我们把 $\mathbf{C}[\mathbf{G}]$ 经 $\pi$ 在 $\operatorname{Stell}_{r}(\mathbf{G})$ 中的像与它等同。

**c)** 线性迹映射 $\operatorname{Tr} \colon \mathbf{C}[\mathrm{G}] \to \mathbf{C}$（满足 $\operatorname{Tr}(1) = 1$ 且对 $\operatorname{Tr}(g) = 0$ 有 $g \neq 1$）可延拓为连续线性映射 $\operatorname{Stell}_r(\mathrm{G}) \to \mathbf{C}$。

**d)** 我们有 $\operatorname{Tr}(xy) = \operatorname{Tr}(yx)$（对一切 $x$ 与 $y$，它们都属于 $\operatorname{Stell}_r(G)$）。

**e)** 我们有：对一切 $\operatorname{Tr}(xx^{*}) \geqslant 0$ 属于 $x$，$\operatorname{Stell}_r(G)$；且 $\operatorname{Tr}(xx^{*}) = 0$ 当且仅当 $x = 0$。

**f)** 设 e 是 C[G] 的一个幂等元，满足 $e \neq 0$ 且 $e \neq 1$。证明 $0 < \operatorname{Tr}(e) < 1$。（利用习题 3。）

**g)** 设 e 是 Z[G] 的一个幂等元。证明 e = 0 或 e = 1。（“Kaplansky 定理”。）

**h)** 设 x 是 C[G] 的一个元素。则 x 可逆，当且仅当它左可逆，当且仅当它右可逆。

**i)** 设 n 为严格正的整数。类型为 $(n, n)$ 且系数在 C[G] 中的矩阵 x 可逆，当且仅当它左可逆，当且仅当它右可逆。

## 解答

以 $\delta_g$ 记 $\ell^2(G)$ 的标准基向量。

**a)** 对群基元，$(gh)^{-1}=h^{-1}g^{-1}$ 保证反乘法性，取逆两次得原元。延以系数共轭即是对合。

**b)** 左平移 $\pi(g)\delta_h=\delta_{gh}$ 是酉算子，且 $\pi(g)^*=\pi(g^{-1})$。线性延拓为幺对合态射，满足 $\|\pi(\sum_g a_g[g])\|\le\sum_g|a_g|$，故对群代数的 $\ell^1$ 范数连续。作用到 $\delta_e$ 得原来的系数向量，故单射。其算子范数闭包为幺 $C^*$-子代数。若题中“连续”特指前面提到的 $\ell^2$ 子空间范数，这一断言一般不成立：在 $G=\mathbb Z$，$\sum_{k=1}^N [k]$ 的 $\ell^2$ 范数是 $\sqrt N$，而算子范数为 $N$，由 Fourier 变换后乘以 $\sum_{k=1}^N e^{ikt}$ 得出。

**c)** $\tau(T)=\langle\delta_e,T\delta_e\rangle$ 是有界线性形式，且在群基上正好具有题给值。

**d)** 对群基，$\tau([g][h])=\mathbf1_{\{gh=e\}}=\mathbf1_{\{hg=e\}}$。线性及连续性给出一般迹恒等式。

**e)** $\tau(TT^*)=\|T^*\delta_e\|^2\ge0$。闭包中的每个元及其伴随都与全部右平移交换。如果 $T^*\delta_e=0$，则 $T^*$ 消去所有 $\delta_g$，故 $T=0$。所以迹忠实。

**f)** 由习题 3 在 $C^*$ 情形的证明，幂等元 $e$ 与自伴投影 $p$ 相似；迹性质给出 $\tau(e)=\tau(p)$。若 $e\ne0,1$，$p$ 与 $1-p$ 都非零且正，由 e) 有 $\tau(p)>0$、$\tau(1-p)>0$，结合 $\tau(1)=1$ 即得严格区间。

**g)** $\mathbb Z[G]$ 元素的迹是单位元处整数系数，所以不能落在 $(0,1)$。由 f) 只有 $0,1$ 两个幂等元。

**h)** 若 $yx=1$，则 $xy$ 为幂等元且迹为 $1$；f)（其证明适用于整个约化代数）推出 $xy=1$。若 $xy=1$，同理。因而在群代数中已有的单侧逆就是双侧逆。

**i)** 在矩阵 $C^*$-代数 $M_n(\operatorname{Stell}_r(G))$ 上，取 $\tau_n((a_{ij}))=n^{-1}\sum_i\tau(a_{ii})$。由迹性质它是迹，且 $\tau_n(XX^*)=n^{-1}\sum_{i,j}\tau(x_{ij}x_{ij}^*)$ 表明它忠实、正且归一化。因此 f)、h) 的论证逐字适用此矩阵代数，特别对群代数系数的矩阵，单侧逆推出双侧逆。

---
