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

设 $p \in [1,2]$ 与 $q \in [2, +\infty]$ 满足 $1/p + 1/q = 1$。

**a)** 设 $f \in \mathcal{K}(G)$。证明 $\|\mathcal{F}(f)\|_{q} \leqslant \|f\|_{p}$（这一不等式对 p = 1 与 p = 2 成立。一般情形，利用 M. Riesz 不等式（INT，IV，§6，习题 18）。）

**b)** 由此推出 $\mathcal{F}$ 在 $\mathcal{K}(\mathrm{G})$ 上的限制可延拓为从 $\mathrm{L}^p (\mathrm{G})$ 到 $\mathrm{L}^q (\widehat{\mathrm{G}})$ 中的一个连续线性映射，它在 $\mathrm{L}^p (\mathrm{G})\cap \mathrm{L}^1 (\mathrm{G})$ 上以及 $\mathrm{L}^p (\mathrm{G})\cap \mathrm{L}^2 (\mathrm{G})$ 上都与 Fourier 变换相一致。

## 解答

**a)** $L^1\to L^\infty$ 的范数至多 $1$，Plancherel 给 $L^2\to L^2$ 的范数为 $1$。二变换在交上相容，用 Riesz 插值取 $1/p=1-\theta/2$、$1/q=\theta/2$，即得 Hausdorff–Young 不等式。

**b)** 用 $\mathcal K(G)$ 在 $L^p$ 的稠密性作唯一延拓。若 $f\in L^p\cap L^r$，$r=1$ 或 $2$，截幅、截集后用 Haar 测度的正则性可在 $\|\cdot\|_p+\|\cdot\|_r$ 下同时用 $\mathcal K(G)$ 逼近。其变换在 $L^q$ 和在对应的 $L^\infty$ 或 $L^2$ 都有极限。两种收敛都蕴含在有限测度集上依测度收敛，故同一个极限。

---
