## 题面

**第 8 题**

第 5 节的约定除非另有说明均有效。

**(a)** 设 $\mathfrak{g}_0$ 为 3 维实可解李代数，使得 $\mathcal{D}\mathfrak{g}_0$ 交换且 2 维。设 $\mathfrak{g}$ 为由 $\mathfrak{g}_0$ 通过将基域从 $\mathbf{R}$ 扩张到 $\mathbf{C}$ 而得到的代数。对 $x \in \mathfrak{g}$，令 $u_x$ 为 $\mathrm{ad}_{\mathfrak{g}}x$ 在 $\mathcal{D}\mathfrak{g}$ 上的限制。证明 $u_x$ 的特征值或者具有相同的绝对值，或者在 $\mathbf{R}$ 上线性相关。（我们有 $x = \lambda y + z$，其中 $z \in \mathcal{D}\mathfrak{g}$、$y \in \mathfrak{g}_0$、$\lambda \in \mathbf{C}$，因而 $u_x = \lambda u_y$。而 $u_y$ 是 $\mathbf{C}$ 线性地扩张 $\mathcal{D}\mathfrak{g}$ 的一个 $\mathbf{R}$ 线性自同态所得的映射，后者定义在 $\mathcal{D}\mathfrak{g}_{0}$ 上。）

**(b)** 证明存在一个 3 维复可解李代数 g，其 $\mathcal{D}_{\mathfrak{g}}$ 交换且 2 维，并且存在 g 的元素 $x$，使得 $\mathrm{ad}_{\mathfrak{g}}x$ 在 $\mathcal{D}_{\mathfrak{g}}$ 上的限制的特征值既不具有相同的绝对值，也不在 R 上线性相关。（将 g 构造为 1 维代数与 2 维交换代数的半直积。）

**(c)** 证明 (b) 中构造的代数不能由某个实李代数通过将基域从 $\mathbf{R}$ 扩张到 $\mathbf{C}$ 而得到。

## 解答

**(a)** 令 $\mathfrak d_0=[\mathfrak g_0,\mathfrak g_0]$，则 $\mathfrak d=\mathfrak d_0\otimes\mathbb C$。取 $y\in\mathfrak g_0\setminus\mathfrak d_0$，任意 $x\in\mathfrak g$ 可写为 $\lambda y+z$（$z\in\mathfrak d$）。因 $\mathfrak d$ 交换，$u_x=\lambda u_y$。实二维线性算子 $u_y$ 的两个本征值或都为实数，或互为复共轭。前者乘同一复标量后在 $\mathbb R$ 上线性相关，后者乘同一复标量后模长相同。

**(b)** 取 $\mathfrak g=\mathbb Cx\ltimes(\mathbb Cy+\mathbb Cz)$，其中 $[x,y]=y,\ [x,z]=2iz$，而 $y,z$ 对易。因作用可逆，导出代数正是 $\mathbb Cy+\mathbb Cz$，$u_x$ 的两个本征值为 $1,2i$，模长不同且实线性无关。

**(c)** 实形式若存在，其导出代数复化恰为 $\mathfrak d$，故自身交换且实维数二。于是（a）的条件会成立，和（b）矛盾。

---
