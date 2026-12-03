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

设 $G_{d}$ 是赋以离散拓扑的群 G，并设 $\chi$ 是 $G_{d}$ 的一个酉特征标。对每个整数 $n \geqslant 1$、所有元素 $x_{1}, \ldots, x_{n} \in G$ 及每个 $\varepsilon > 0$，存在 $\widehat{x} \in \widehat{G}$ 使 $|\langle\widehat{x}, x_{i}\rangle - \chi(x_{i})| \leqslant \varepsilon$（对 $1 \leqslant i \leqslant n$）。（$G_{d}$ 到 G 中的典范单射的对偶是 $\widehat{G}$ 到 $\widehat{G}_{d}$ 中的一个态射，其像由 II，第 229 页推论 5 是稠密的。）

## 解答

$G_d\to G$ 是连续单射，故其对偶 $\widehat G\to\widehat{G_d}$ 有稠密像：其像的零化子恰为原同态的核。$\widehat{G_d}$ 的紧开拓扑就是在有限集上一致收敛，于是在 $x_1,\ldots,x_n$ 上可以将 $\chi$ 逼近到误差小于 $\varepsilon$。

---
