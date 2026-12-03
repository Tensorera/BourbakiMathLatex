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

设 $r \geqslant 1$ 为整数。我们用 $\mathcal{S}(\mathbf{T}^r)$ 表示 $\mathbf{T}^r$ 上无穷次可微函数所成的复向量空间，并用 $\mathcal{S}(\mathbf{Z}^r)$ 表示由满足如下条件的函数 $f\colon \mathbf{Z}^r \to \mathbf{C}$ 所成的复向量空间：对每个实数 $A > 0$，有 $f(n) = O(\|n\|^{-A})$（当 $\|n\| \to +\infty$ 时）。

**a)** 赋以半范数

$$
p _ {\mathrm{A}} (f) = \sup _ {n \in \mathbf {Z} ^ {r}} \| n \| ^ {\mathrm{A}} | f (n) |,
$$

时，空间 $\mathcal{S}(\mathbf{Z}^{r})$ 是一个 Fréchet 空间。

**b)** 对每个实数 $p \in [1, +\infty[$，空间 $\mathcal{S}(\mathbf{Z}^{r})$（相应地，空间 $\mathcal{S}(\mathbf{T}^{r})$）在 $\mathrm{L}^{p}(\mathbf{Z}^{r})$（相应地，在 $\mathrm{L}^{p}(\mathbf{T}^{r})$ 中）稠密。

**c)** $T^{r}$ 的 Fourier 变换在 $\mathcal{S}(\mathbf{T}^{r})$ 上的限制是一个从 $\mathcal{S}(\mathbf{T}^{r})$ 到 $\mathcal{S}(\mathbf{Z}^{r})$ 中的同构，其逆是 Fourier 余变换的限制。

$d)$ 拓扑向量空间 $\mathcal{S}(\mathbf{Z}^{r})$ 同构于 $\mathcal{S}(\mathbf{R}^{n})$，特别地，$c$ 是一个 Montel 空间。（利用习题 3。）

## 解答

**a)** 按字面只取 $A>0$ 时，所有半范数都忽略 $f(0)$，所以不 Hausdorff。应加入 $|f(0)|$，或用 $(1+\|n\|)^A$。后者只需正整数 $A$ 的可数族。每个 Cauchy 序列逐点收敛，在每个加权上确界范数下由取极限得到同样的 Cauchy 界，故空间完备且可度量。

**b)** 在格点用有限支集函数截断；在环面用连续函数的 $L^p$ 稠密性，以及三角多项式在连续函数中的一致稠密性。

**c)** 反复分部积分，例如对 $(1-\Delta)^k f$ 求 Fourier 系数，给出 $\sup_n(1+\|n\|^2)^k|\widehat f(n)|\le\|(1-\Delta)^k f\|_1$。反向，快速衰减序列的 Fourier 级数连同任阶逐项微分绝对一致收敛，由 $\sum(1+\|n\|)^{-r-1}<\infty$ 控制各阶导数。于是两个线性算子互逆且连续。

**d)** 设 $n\ge1$。习题 3 的 Hermite 基取 $n$ 重张量后为 $L^2(\mathbf R^n)$ 的正交基 $H_\alpha$，且 $L=-\Delta+4\pi^2|x|^2$ 的本征值是 $2\pi(2|\alpha|+n)$。这个等式由 Hermite 导数定义或升降算子 $\partial_j+2\pi x_j$、$-\partial_j+2\pi x_j$ 直接算得。故对 Schwartz 函数，用 $\langle L^k f,H_\alpha\rangle$ 估计其系数，得到关于 $\alpha$ 的任意阶快速衰减。反向，对任意 $x^\beta\partial^\gamma$，把它写成这些升降算子的有限和。一次升降只移动一个指标且系数是 $O(\sqrt{1+|\alpha|})$，故 $\|x^\beta\partial^\gamma H_\alpha\|_2$ 以多项式增长；再在该表达式上对导数用 Sobolev 不等式，给同样类型的上确界估计。由此任意快速衰减系数的 Hermite 级数在全部 Schwartz 半范数下绝对收敛，且系数对应为拓扑同构。按范数递增枚举 $\mathbf N^n$ 与 $\mathbf Z^r$，其对应的权重至多相差正幂，因为半径 $R$ 的格点数分别与 $R^n,R^r$ 同阶，故两快速衰减序列空间同构。格点 Schwartz 空间的有界集在任一较低权范数下有一致小尾部，可以用有限坐标截断和对角抽取得到相对紧性，于是它与相应 Schwartz 空间都是 Montel 空间。

---
