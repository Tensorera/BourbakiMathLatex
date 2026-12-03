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

设 $f \in \mathrm{L}^1(\mathrm{G})$。设 $\mathrm{F}$ 是在开集 $\mathrm{U}$（$\mathbf{C}$ 中的）内定义的全纯函数。假设 $\mathrm{U}$ 包含 $\mathcal{F}(f)$ 的值集，且当 $\mathrm{G}$ 非离散时，再假设 $0 \in \mathrm{U}$ 且 $\mathrm{F}(0) = 0$。

则存在 $g \in \mathrm{L}^{1}(\mathrm{G})$ 使 $\mathrm{F} \circ \mathcal{F}(f) = \mathcal{F}(g)$（利用全纯函数演算。）

## 解答

在离散情形，卷积代数 $L^1(G)$ 有单位，Gelfand 谱等于 $\widehat G$，于是 $f$ 的谱恰是 $\widehat f(\widehat G)$。对 $f$ 作全纯函数演算得 $g=F(f)$，其在每个特征标处的值是 $F(\widehat f)$。

若 $G$ 非离散，在单位化 $A$ 中另有增广特征标 $\epsilon$，于是 $\sigma_A(f)=\widehat f(\widehat G)\cup\{0\}\subset U$。全纯演算给 $g\in A$，且 $\epsilon(g)=F(\epsilon(f))=F(0)=0$，故 $g\in L^1(G)$，其余特征标仍给所需等式。

---
