## 题面

设 X 是局部紧空间，$\mu$ 是 X 上的实测度，K 是 X 的紧子集，$(f_n)$ 是定义在 K 上且分隔 K 的点的有界 $\mu$ -可测数值函数序列。证明：对定义在 K 上的每个有界 $\mu$ -可测数值函数 g 以及每个 $\varepsilon > 0$，存在一个多项式 $h = \mathrm{P}((f_n))$（$f_n$ 的）以及 K 的紧子集 $\mathrm{K}_1$，使得 $\|h\| \leqslant 2\|g\|$、$|\mu|(\mathrm{K} - \mathrm{K}_1) \leqslant \varepsilon$，且对每个 $x \in \mathrm{K}_1$，$|h(x) - g(x)| \leqslant \varepsilon$。（考察映射 $x \mapsto (f_n(x))$（K 到 $\mathbf{R}^{\mathbf{N}}$ 中的）及其像的闭包，并适当应用 Stone--Weierstrass 定理。）由此推出，对 $1 \leqslant p < +\infty$，$f_n$ 的多项式所成的集在 $\mathcal{L}^p(\mathrm{K})$ 中稠密。当把序列 $(f_n)$ 换成分隔 K 的点的不可数有界可测函数族时，这些性质还成立吗？

## 解答

令 $M_n=\sup_K|f_n|$，取映射 $T:K\to P=\prod_n[-M_n,M_n]$，$T(x)=(f_n(x))_n$。$T$ 单射，且 $P$ 紧。由 $g$ 及各 $f_n$ 的可测性，在 $K$ 内可取一个紧集 $K_1$，使 $|\mu|(K\setminus K_1)\le\varepsilon$，且 $g$ 及所有 $f_n$ 在 $K_1$ 上连续：逐个使用 Lusin 性，分配测度损失总和不超过 $\varepsilon$，再取所得紧集的交。于是 $T|_{K_1}$ 是到紧像的同胚。令 $L=\overline{T(K)}\subset P$，用 Tietze 定理将 $g\circ(T|_{K_1})^{-1}$ 从闭集 $T(K_1)$ 连续延拓到 $L$，保持上确界范数 $\le\|g\|$。

坐标多项式在 $L$ 上含常数、分离点，故由实 Stone–Weierstrass 定理可在全体 $L$ 上一致逼近延拓，误差取 $\le\min(\varepsilon,\|g\|)$（$g$ 恒零时直接取零）。复合 $T$，得到多项式 $h$，全 $K$ 上 $\|h\|\le2\|g\|$，而在 $K_1$ 上 $|h-g|\le\varepsilon$。所以
\[
N_p(h-g)^p\le\varepsilon^p|\mu|(K)+(3\|g\|)^p\varepsilon.
\]
令 $\varepsilon\downarrow0$，再用有界可测函数在 $\mathcal L^p(K)$ 中稠密（截断），得多项式稠密。

不可数族情形一般不能保持。取 $K=[0,1]$ 与勒贝格测度，以所有单点的指示函数为生成族。它们有界、可测且分离点，但任一多项式只涉及有限多个单点，故几乎处处等于常数。所以这些多项式在 $\mathcal L^p(K)$ 中不稠密。若取 $g(x)=x$，在测度至少 $1-\varepsilon$ 的紧集上作误差 $\le\varepsilon$ 的逼近也不可能，当 $0<\varepsilon<1/3$ 时，任一常数在误差范围内只覆盖长度至多 $2\varepsilon$。

---
