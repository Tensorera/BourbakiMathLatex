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

设 G 是一个有限交换群。我们给 G 赋以总质量为 1 的 Haar 测度。

**a)** 证明若 f 非零，则

$$
\operatorname{Card} (\operatorname{Supp} (f)) \operatorname{Card} (\operatorname{Supp} (\widehat {f})) \geqslant \operatorname{Card} (\mathrm{G})
$$

不确定性原理；注意

$$
\| \widehat {f} \| _ {\infty} \leqslant \frac {1}{\mathrm{Card(G)}} \sum_ {x \in \mathrm{G}} | f (x) |
$$

并应用 Cauchy–Schwarz 不等式与 Plancherel 公式。）

**b)** 确定等号成立的情形。

## 解答

**a)** 设 $N=|G|$，$a=|\operatorname{supp}f|$，$b=|\operatorname{supp}\widehat f|$。在规范化 Haar 下
$$
\|f\|_2^2=\sum_\chi|\widehat f(\chi)|^2
\le b\|\widehat f\|_\infty^2
\le b\|f\|_1^2
\le \frac{ab}{N}\|f\|_2^2.
$$
消去非零范数。

**b)** 等号要求 $f$ 在 $A=\operatorname{supp}f$ 上模长为常数，且每个非零 Fourier 系数达到三角不等式等号。选其中一个频率 $\chi_0$，则 $f=c\chi_0 1_A$。对其他非零频率 $\chi$，$\chi\chi_0^{-1}$ 在 $A$ 上恒定，故属于 $H^\perp$，其中 $H$ 由诸差 $x-y$（$x,y\in A$）生成。于是 $A$ 含于一个 $H$ 陪集，且 $b\le |H^\perp|=N/|H|$。$ab=N$ 迫使 $A$ 为整个陪集。反之任一 $c\chi_0 1_{a_0+H}$（$c\ne0$）的频域支集正是 $\chi_0H^\perp$，取等。

---
