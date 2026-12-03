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

设 $(\mathrm{G}_{i})_{i\in\mathrm{I}}$ 是一个局部紧交换群族。对每个 $i\in I$，设 $H_{i}$ 是 $G_{i}$ 的一个紧开子群。设 G 是诸 $G_{i}$ 关于诸 $H_{i}$ 的局部直积。对每个 $\chi\in\widehat{G}$，设 $\chi_{i}$ 是 $\chi$ 在 $G_{i}$ 上的限制。证明 $\chi\mapsto(\chi_{i})_{i\in\mathrm{I}}$ 是拓扑群 $\widehat{G}$ 到诸 $\widehat{G}_{i}$ 关于诸 $H_{i}^{\perp}$ 的局部直积上的一个同构。

## 解答

置 $H=\prod_i H_i$。紧积 $H$ 的连续特征标只涉及有限个坐标。事实上，可令一个基本单位邻域的像包含在单位圆不含非平凡子群的一段小弧内，于是该邻域所含的尾部整子群必须映为 $1$。故对 $\chi\in\widehat G$，其 $\chi_i$ 除有限个以外属于 $H_i^\perp$。反之满足此条件的族给出 $\chi((g_i))=\prod_i\chi_i(g_i)$，每点仅有限个因子非平凡，且在开子群 $H$ 上连续，故整体连续。两个构造互逆，因为有限支集族稠密。

$H^\perp$ 是 $\widehat G$ 的紧开子群，并且通过 $G/H=\bigoplus_i G_i/H_i$ 与 $\prod_i H_i^\perp$ 拓扑同构。后者也是目标限制积的紧开子群，故双射在整个群上为拓扑同构。

---
