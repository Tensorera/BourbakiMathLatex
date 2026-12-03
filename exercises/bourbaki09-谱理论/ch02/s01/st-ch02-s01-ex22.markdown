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

设 $p$ 是素数。设 $K$ 是 $\mathbf{Q}_p$（$p$ 进数域）的一个有限扩张；它是一个局部紧非离散域。设 $t: K \to \mathbf{Q}_p$ 是迹映射。用 $\lambda: \mathbf{Q}_p \to \mathbf{Q}$ 表示 II，第 237 页命题 20 中定义的映射。

**a)** K 的加法群借助映射 $(x,y)\mapsto\exp(2i\pi\lambda(t(xy)))$ 与自身对偶。我们用这个映射把 K 与其对偶等同。

对每个整数 $n \geqslant 1$，我们用 $\mathcal{S}(\mathrm{K}^{n})$ 表示从 $K^{n}$ 到 C 的局部常值且具有紧支集的函数所成的复向量空间。

**b)** Fourier 变换在 $\mathcal{S}(K^{n})$ 上的限制是一个自同构，其逆是 Fourier 余变换的限制。

**c)** 对每个实数 $p \in [1, +\infty[$，空间 $\mathcal{S}(\mathrm{K}^n)$ 在 $\mathrm{L}^p (\mathrm{K}^n)$ 中稠密。

## 解答

**a)** 取 $K$ 的一组 $\mathbf Q_p$ 基底。由 $K\simeq\mathbf Q_p^d$ 及 $\mathbf Q_p$ 自对偶，每个特征标来自唯一的 $\mathbf Q_p$ 线性型 $\ell$，即 $x\mapsto\exp(2\pi i\lambda(\ell(x)))$，且这个识别是拓扑的。特征零的有限扩张可分，迹配对 $(x,y)\mapsto t(xy)$ 非退化，故每个 $\ell$ 唯一写成 $t(xy)$。

**b)** 每个局部常值紧支集函数都是有限个 $a+U$ 的指标函数的线性组合，$U$ 可统一取足够小的紧开加法子群。该指标的变换为 $m(U)\overline{\langle a,y\rangle}\mathbf1_{U^\perp}(y)$，而 $U^\perp$ 紧开，特征标在紧开子群上的核仍开，故变换仍在 $\mathcal S$。反演用相容 Haar 测度给出逆。

**c)** $K^n$ 的紧开陪集构成一组基。连续紧支集函数在紧支集的紧开邻域上可用有限紧开分割一致逼近，且邻域外都取零，因此 $L^p$ 也可逼近。再用 $C_c$ 在 $L^p$ 中的稠密性。

---
