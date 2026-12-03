## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

设 F 为 $\widehat{\mathbf{G}}$ 的闭子集。设 K 为 $\widehat{\mathbf{G}}$ 的紧子集，使得 $\mathrm{F} \cap \mathrm{K} = \varnothing$。证明存在 G 上可积的连续函数 $g$，使得 $\mathcal{F}(g)$ 在 F 上等于 0，在 K 上等于 1。（设 $f \in \mathrm{L}^{1}(\mathrm{G})$ 满足 $\mathcal{F}(f)$ 在 F 上为零且在 K 上等于 1；考察 $f * \varphi$，其中 $\varphi$ 是形如 $h * h'$ 的函数的 Fourier 变换（$h \in \mathcal{K}(\widehat{\mathrm{G}})$，$h' \in \mathcal{K}(\widehat{\mathrm{G}})$，且 $h * h' = 1$ 在 K 上）。）

## 解答

若 $K$ 为空，取 $g=0$。设 $K$ 非空。取对偶群中的一个对称、相对紧的开单位元邻域 $U$，使 $K\overline U^2$ 与 $F$ 不交。这可由 $K$ 的紧性和 $F$ 的闭性得到。记 $m$ 为对偶 Haar 测度，令
$$
H=1_{KU}*1_{U^{-1}}/m(U).
$$
它是连续函数，支集包含在 $K\overline U^2$ 中。若 $\chi\in K$，则 $\chi u\in KU$ 对所有 $u\in U$ 成立，故 $H(\chi)=1$。

令 $p,q$ 分别为 $1_{KU},1_{U^{-1}}$ 的逆 Fourier 变换。两示性函数都在 $L^1\cap L^2$ 中，故 $p,q$ 连续且在 $L^2(G)$ 中。于是 $g=pq/m(U)$ 连续且可积，其 Fourier 变换为 $H$。这满足两个指定的取值条件。

---
