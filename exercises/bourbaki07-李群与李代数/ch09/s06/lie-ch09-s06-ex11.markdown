## 题面

**第 11 题**

设 $u$ 是 $G$ 的一个阶为 2 的自同构；用 $K$ 表示 $u$ 的不动点集合的单位元连通分支，$\mathfrak{k}$ 表示它的李代数，$X$ 表示对称空间 $G / K$（§1，习题 8）。

**a)** 证明 X 上每个 G-不变微分形式 $\omega$ 都满足 $d\omega = 0$（注意 $u$ 在 $\mathrm{Alt}^p (\mathfrak{g} / \mathfrak{k})$ 上诱导乘以 $(-1)^p)$）。

**b)** 由此推出，从分次代数 $\mathrm{H}(\mathrm{G}/\mathrm{K})$ 到由 K-不变元素组成的 $\operatorname{Alt}(\mathfrak{g}/\mathfrak{k})$ 的分次子代数有一个同构。

**c)** 置 $b_{i}(\mathrm{G / K}) = \dim_{\mathbf{R}}\mathrm{H}^{i}(\mathrm{G / K})$（对 $i\geq 0$）；对 $k\in \mathrm{K}$，用 $\mathrm{Ad}^{-}k$ 表示 $\mathrm{Ad}k$ 在 $\mathrm{L}(u)$ 的特征值为 $-1$ 的特征子空间上的限制。设 $dk$ 是 $\mathbf{K}$ 上总质量为 1 的 Haar 测度。证明公式 $b_{i}(\mathrm{G / K}) = \int_{\mathrm{K}}\mathrm{Tr}\wedge^{i}(\mathrm{Ad}^{-}k)dk$ 与 $\sum_{i > 0}b_{i}(\mathrm{G / K})\mathrm{X}^{i} = \int_{\mathrm{K}}\det (1 + \mathrm{XAd}^{-}k)dk$。

**d)** 证明若此外 K 还是极大秩的，则代数 $\mathrm{H}(\mathrm{G}/\mathrm{K})$ 的奇数部分为零（注意 $u = \operatorname{Int} k$，其中 $k \in K$）。

**e)** 计算分次代数 $\mathrm{H}(\mathbf{S}_{n})$。由此推出 $S_{n}$ 具有一个李群结构（与其流形结构相容）当且仅当 n 等于 1 或 3。

## 解答

**a)** $u$ 诱导 $G/K$ 上保持基点的对称，基点处的微分在 $\mathfrak g/\mathfrak k$ 上为 $-1$，故对 $G$-不变 $p$ 形式的拉回为 $(-1)^p$。它与外微分交换，而在次数 $p+1$ 的不变形式上为 $(-1)^{p+1}$，故 $d\omega=0$。

**b)** 取基点值给出不变微分形式与 $(\Lambda(\mathfrak g/\mathfrak k)^*)^K$ 的分次代数同构（这里外代数取在对偶空间上）。由 a) 微分为零，由定理 2 不变复形计算上同调，得所需式。

**c)** $\mathfrak g/\mathfrak k$ 与 $L(u)$ 的 $-1$ 特征空间是 $K$-等变同构。对各外幂的对偶表示取 Haar 平均投影的迹，再按 $k\mapsto k^{-1}$ 换成原表示，得
$$
b_i(G/K)=\int_K\operatorname{Tr}\bigl(\Lambda^i(\operatorname{Ad}^{-}k)\bigr)\,dk.
$$
将各外幂迹合并为行列式便得到第二式。题面中的求和应包括 $i=0$，因为行列式的常数项为 $1=b_0(G/K)$；若从 $i>0$ 起，则右端须减 $1$。

**d)** 取 $K$ 的极大环面 $T$。极大秩使它同时为 $G$ 的极大环面，且 $u$ 逐点固定它。于是 $L(u)$ 在每个根空间上是单位模标量，这些标量由其在简单根空间上的值决定：它保持括号，而简单正、负根空间生成导代数。简单根角色给出 $T\to\prod_{\alpha\text{ 简单}}\mathbb U(1)$ 的满射，因为微分满射。因此选 $k\in T\subset K$ 实现这些标量，则 $u=\operatorname{Int}k$，因为两者有相同的微分且 $G$ 连通。$\operatorname{Int}k$ 在 $K$-不变形式的基点值上作用恒等，同时该作用在奇次数为 $-1$。所以奇次数全消失。

**e)** 当 $n\ge1$，写 $S^n=\mathrm{SO}(n+1)/\mathrm{SO}(n)$，用一条坐标轴的反射构造上述对称。基点切空间为标准 $\mathbb R^n$。在 $0<i<n$，每个标准外积基元的指标内外各有一个坐标，选择同时反转这两个坐标的行列式 $1$ 元素，便迫使该基元在不变向量中的系数为零；顶次和零次均不变。因此 $H(S^n)$ 只有 $1$ 及一个次数 $n$ 的生成元 $\omega$，且 $\omega^2=0$。若它是连通紧李群，总 Betti 数 $2$ 由习题 6 b) 迫使秩为 $1$。连通紧秩一群要么是一个圆环面，要么李代数为 $A_1$ 型，维数分别为 $1,3$。反过来 $S^1$ 是单位复数群，$S^3$ 是单位四元数群。若额外允许 $n=0$，非连通的两点球也有离散群 $C_2$ 的结构。

---
