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

我们沿用前一习题的记号。我们给 $\widetilde{G}$ 赋以规范化 Haar 测度 $\nu$。设 f 是 G 上的一个概周期函数，而 $\widetilde{f}$

是它到 $\widetilde{\mathrm{G}}$ 上的延拓。我们置

$$
\mathrm{A} (f) = \int_ {\widetilde {\mathrm{G}}} \widetilde {f} (x) \nu (x).
$$

**a)** 设 $\chi \in \widehat{\mathbf{G}}$。函数 $\overline{\chi} f$ 是概周期的。我们于是定义 $\mathcal{P}(f)(\chi) = \mathrm{A}(\overline{\chi} f)$。我们有

$$
\mathrm{A} (| f | ^ {2}) = \sum_ {\chi \in \widehat {\mathrm{G}}} | \mathcal {P} (f) (\chi) | ^ {2}
$$

从而特别地，$A(\overline{\chi}f)=0$ 除去对可数多个 $\chi$ 外均为 0。b) 设 f 是 R 上的一个概周期函数。对每个 $y \in R$，有

$$
\mathcal {P} (f) (y) = \lim _ {\mathrm{T} \to + \infty} \frac {1}{2 \mathrm{T}} \int_ {- \mathrm{T}} ^ {\mathrm{T}} f (x) e ^ {- 2 i \pi x y} d x.
$$

**c)** 设 $\Lambda$ 是 $\mathbf{R}$ 的一个有限子集。在 $\mathbf{R}$ 上由下式定义的函数

$$
f (x) = \sum_ {\lambda \in \Lambda} e ^ {i \lambda x}
$$

在 $\mathbf{R}$ 上是概周期的；试作为 $\Lambda$ 的函数确定由 $y \in \mathbf{R}$（满足 $\mathcal{P}(f)(y) \neq 0$）组成的集。

## 解答

**a)** $\chi$ 延拓为 Bohr 紧化 $\widetilde G$ 的特征标，故 $\bar\chi f$ 也是紧化上连续函数的拉回，从而概周期。$\widehat{\widetilde G}$ 通过拉回恰与 $\widehat G$ 对应，故 $\mathcal P(f)(\chi)$ 是 $\widetilde f$ 的 Fourier 系数。对紧群的 Plancherel 公式给 Parseval 等式。一个平方可和的任意指标族，模长 $\ge1/m$ 的指标对每个 $m\ge1$ 都有限，故支集至多可数。

**b)** 先对有限个特征标的线性组合验证。区间平均 $e^{2\pi iux}$ 在 $u=0$ 时是 $1$、其余时趋零，紧化 Haar 积分具有同样性质。再用前题的一致逼近及两种平均对一致范数的共同界 $1$。

**c)** 每项 $e^{i\lambda x}$ 是频率 $\lambda/(2\pi)$ 的特征标。因此 $f$ 概周期，而谱恰是 $\{\lambda/(2\pi):\lambda\in\Lambda\}$，各非零系数为 $1$。

---
