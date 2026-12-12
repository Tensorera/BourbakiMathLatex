## 题面

**第 5 题**

在习题 2 至 5 中，假设（交换）拓扑环都是线性拓扑化的。若 A 与 B 是两个拓扑环，且 B 是 A-代数，则当定义代数结构的从 A 到 B 的同态为连续时，称 B 是拓扑 A-代数。

设 A 是包含域 $k$ 的 Noether 局部环，m 是 A 的极大理想。假设 A 是形式光滑 $k$-代数（域 $k$ 是离散的）。

**a)** 设 K 是环 $\mathbb{A}/\mathfrak{m}^2$ 的一个表示域（习题 4 b)），$x_1, \ldots, x_d$ 是 m 中其像构成 K-向量空间 $\mathfrak{m}/\mathfrak{m}^2$ 之基的元素。设 $\mathrm{K}[\mathrm{X}_1, \ldots, \mathrm{X}_d]$ 是 $d$ 个未定元 $\mathrm{X}_1, \ldots, \mathrm{X}_d$ 的多项式环，$\mathfrak{n}$ 是它由 $\mathrm{X}_1, \ldots, \mathrm{X}_d$ 生成的理想，$\varphi$ 是从 $\mathrm{K}[\mathrm{X}_1, \ldots, \mathrm{X}_d]$ 到 $\mathbb{A}/\mathfrak{m}^2$ 中的、把 $\mathrm{X}_i$ 映到 $x_i$（$1 \leqslant i \leqslant d$） 且在 K 上诱导恒等映射的同态。则 $\varphi$ 诱导同构 $\overline{\varphi}$（从 $\mathrm{K}[\mathrm{X}_1, \ldots, \mathrm{X}_d]/\mathfrak{n}^2$ 到 $\mathbb{A}/\mathfrak{m}^2$ 上的）。

**b)** 对每个整数 $n \geqslant 1$，存在同态 $\psi_n: \mathbb{A} \to \mathrm{K}[\mathrm{X}_1, \ldots, \mathrm{X}_d]/\mathfrak{n}^{n+1}$，它通过过渡到商诱导 $\overline{\varphi}^{-1}$。这样的同态 $\psi_n$ 是满射。

**c)** 对每个整数 $n \geqslant 1$，A-模 $\mathbf{A} / \mathfrak{m}^{n+1}$ 的长度至少为 $\binom{d+n}{d}$，且有 $\dim(\mathbf{A}) \geqslant d$。

**d)** 对 $k'$（$k$ 的每个有限扩张）以及每个极大理想 $m'$（半局部环 $A \otimes_k k'$ 的），局部环 $(A \otimes_k k')_{m'}$ 都是正则的。

## 解答

这里局部环 $A$ 赋予其极大理想进拓扑。这个惯例保证 $A\to A/\mathfrak m^2$ 连续，正是 b) 所需。

**a)** $A/\mathfrak m^2$ 是 $K$ 加上平方为零的向量空间 $\mathfrak m/\mathfrak m^2$。题给的映射在常数项与一次项上分别给出恒等和一个基同构，且两边的高次项均为零，故得所求同构。

**b)** 记 $S=K[[X_1,\ldots,X_d]]$，以 $\overline\varphi^{-1}$ 将原来的 $k$-结构传给 $S/\mathfrak n^2$。即使 a) 所取 $K$ 不含 $k$ 的像，这个 $k$-结构也能提升到 $S$：在两环的共同素域 $P$ 上，$k$ 是光滑的（习题 4 a)），可逐次提升到诸 $S/\mathfrak n^r$ 并取极限。对现在的拓扑 $k$-代数 $S$ 使用习题 2 a)，将 $A\to A/\mathfrak m^2\simeq S/\mathfrak n^2$ 提升到 $S$，再截断得到 $\psi_n$。该映射是局部同态，且在剩余域与一次分次层为满射。任意更高次分次层都由一次层的单项式及剩余系数张成，所以逐层满射，目标仅有有限层，故 $\psi_n$ 满射。

**c)** $\mathfrak m^{n+1}$ 在目标中为零，故得到 $A/\mathfrak m^{n+1}$ 到目标的满射。目标的 $A$-模长度等于其 $K$-维数（各分次层由同一个剩余域作用），为 $\binom{d+n}{d}$。Hilbert–Samuel 多项式的次数为 $\dim A$，所得下界的次数为 $d$，于是 $\dim A\ge d$。同时 $d$ 为嵌入维数，故 $A$ 正则。

**d)** $A\otimes_k k'$ 是 $A$-有限代数，从而 Noether 且半局部。它由习题 2 d) 在 $k'$ 上形式光滑；用 e) 局部化到 $\mathfrak m'$ 后仍然形式光滑。该局部化的拓扑就是极大理想进拓扑，因为 $\mathfrak m$ 扩张后的商是 Artin 局部环，故两种理想幂列共尾。对该局部环应用 a)–c) 即得正则性。

---
