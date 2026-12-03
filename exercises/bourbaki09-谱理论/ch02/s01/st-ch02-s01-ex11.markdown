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

设 G 是一个有限交换群，d 是一个整数 $\geqslant 1$。证明对所有 $x \in G$ 及每个 $\chi \in \widehat{G}$，有

$$
\sum_{\substack{y\in \mathrm{G}\\ y^{d} = x}}\chi (y) = \sum_{\substack{\eta \in \widehat{\mathrm{G}}\\ \eta^{d} = \chi}}\eta (x).
$$

## 解答

记 $K=\ker P_d$、$L=P_d(G)$。若 $x\notin L$，左边是空和，右边即使有解 $\eta_0$，所有解也为 $\eta_0L^\perp$，其在 $x$ 处的求和由正交性为零。若 $x\in L$，取 $y_0^d=x$。左边为 $\chi(y_0)\sum_{k\in K}\chi(k)$。若 $\chi|_K\ne1$，该和为零且不存在 $\eta$。若 $\chi|_K=1$，$\chi$ 沿 $P_d$ 定出 $L$ 上的特征标并可延到 $G$，故有 $\eta_0$。右边为 $\chi(y_0)|L^\perp|$，等于左边，因为 $|L^\perp|=[G:L]=|K|$。

---
