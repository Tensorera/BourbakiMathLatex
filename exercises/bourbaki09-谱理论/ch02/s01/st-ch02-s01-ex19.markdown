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

设 $n \in N$，并设 $f \in \mathrm{L}^{1}(\mathbf{R}^{n})$（相应地，$\mathrm{L}^{2}(\mathbf{R}^{n})$）满足 $f \circ \sigma = f$（对 $\sigma$，即特殊正交群 $\mathrm{SO}(n, \mathbf{R})$ 的每个元素）。则 f 的 Fourier 变换 $\widehat{f}$ 满足 $\widehat{f}(\sigma(y)) = \widehat{f}(y)$（对所有 $\sigma \in \mathrm{SO}(n, \mathbf{R})$ 及每个 $y \in R^{n}$；相应地，对几乎每个 $y \in R^{n}$）。

## 解答

变量替换给出 $\widehat{f\circ\sigma}=\widehat f\circ\sigma$，因为 $\sigma$ 正交且保体积。这在 $L^1$ 时逐点成立。在 $L^2$ 时由 $L^1\cap L^2$ 的稠密性及 Plancherel 连续延拓，故对每个 $\sigma$ 有几乎处处等式。如果要取一个同时旋转不变的代表元，可沿紧群 $\mathrm{SO}(n)$ 的 Haar 概率测度平均，或在极坐标中取角向平均。

---
