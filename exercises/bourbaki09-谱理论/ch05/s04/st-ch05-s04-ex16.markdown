## 题面

设 $r \geqslant 1$ 为整数，G 为 $\mathbf{U}(\mathbf{C}^{r})$ 的连通紧子群，它在 $C^{r}$ 上不可约地作用。我们用 D 表示 $\mathbf{U}(\mathbf{C}^{r})$ 中由对角矩阵组成的子群。

**a)** 设 A 为 D 的一个含于 G 在 $\mathbf{U}(\mathbf{C}^{r})$ 中的正规化子内的子群。设 S 为 $\widehat{A}$ 中由对角系数 $a = (a_{i,j}) \mapsto a_{i,i}$ （$1 \leqslant i \leqslant r$ ）组成的子集。假设 S 含有 r 个元素，且方程

$$
\chi_ {1} \chi_ {2} ^ {- 1} = \chi_ {3} \chi_ {4} ^ {- 1}
$$

（其中 $\chi_{i} \in S$ ）只有形如 $(\chi_{1}, \chi_{1}, \chi_{3}, \chi_{3})$ 与 $(\chi_{1}, \chi_{2}, \chi_{1}, \chi_{2})$ 的解（这时称 $S$ 是一个 Sidon 集）。

若 G 是半单的，证明 $\mathbf{G} = \mathbf{S}\mathbf{U}(\mathbf{C}^{r})$ 。（考虑 A 在 $\operatorname{End}(\mathbf{C}^{r})$ 上的表示，并由假设推出 G 的复化李代数在 D 的共轭下稳定。）

**b)** 群 G 含有 $\mathbf{SU}(\mathbf{C}^{r})$ ，当且仅当存在元素 $g \in G$ ，使得 g 的特征值互不相同并在 $C^{*}$ 中构成一个 Sidon 集。

## 解答

**(a)** 用 $E_{ij}$ 表示矩阵单位。在共轭作用下，$E_{ij}$（$i\ne j$）有权 $\chi_i\chi_j^{-1}$；对角空间具有平凡权。Sidon 条件确保所有非对角权互异且非平凡。因此任何 $A$ 不变子空间在这些一维空间与对角空间之间分解。这也可对 $A$ 的闭包取权投影，因为正规化子闭。$G$ 的复化李代数 $\mathfrak g_\mathbb C$ 为 $A$ 不变，故由这一分解也被整个对角群 $D$ 保持。

把 $i,j$ 连边若 $E_{ij}\in\mathfrak g_\mathbb C$。由 $\mathfrak g_\mathbb C$ 对取伴随封闭，条件关于 $i,j$ 对称。若图不连通，则按上述分解，$\mathfrak g_\mathbb C$ 保持各连通分支的坐标子空间。$G$ 连通，亦保持这些子空间，违背不可约性。故图连通，再用 $[E_{ij},E_{jk}]=E_{ik}$ 沿路径可得到全部非对角矩阵单位，其换位子给出全部无迹对角矩阵。于是 $\mathfrak{sl}_r\subset\mathfrak g_\mathbb C$。半单性又保证迹为零（半单李代数由换位子生成），所以等号成立。紧实形式位于 $\mathfrak u(r)$，故是 $\mathfrak{su}(r)$，连通子群因而等于 $\mathrm{SU}(r)$。

**(b)** 若有这样的 $g$，将它酉对角化，并对生成的循环群 $A=\langle g\rangle$ 用前述论证：特征标值在生成元处就已经满足题示互异与 Sidon 条件。上面推出 $\mathfrak{sl}_r$ 包含的步骤并不需要半单性，故 $G$ 含 $\mathrm{SU}(r)$。反过来，在 $\mathrm{SU}(r)$ 的对角极大环面内避开有限个等式 $z_i=z_j$ 及非平凡的 $z_i/z_j=z_k/z_l$。每个这种等式给出真闭子集，因为相应的整指数差总和为零，且它不会是非零的全一向量，因而不是行列式一的关系。有限个真子环面的并不能覆盖环面，故可选到所需特征值。$r=1$ 时条件均退化为平凡结论。

---
