## 题面

**第 10 题** ¶

在下面的习题中，(W, S) 表示一个 Coxeter 系统。我们假设 S 是有限的；它的基数称为 (W, S) 的秩。我们把 W 与 $\mathbf{GL}(\mathbf{E})$ 的一个子群借助 $\sigma$ 等同起来（cf.~nos. 3 与 4）。

设 G 是 GL(E) 的一个包含 W 的闭子群。假设 G 是幺模的（Integration, Chap. VII, §1, no. 3）。设 D 是包含在 C 中的 E* 的一条半直线，设 GD 是 D 在 G 中的稳定子群。

**a)** 设 $\Delta$ 是元素 $g \in G$（满足 $g(D) \subset C$）所组成的集合。证明 $\Delta$ 是开的，在 $G_D$ 的右乘下稳定，且复合映射 $\Delta \to G \to W \backslash G$ 是单射，其中 $W \backslash G$ 表示 $G$ 关于 $W$ 的右陪集的齐性空间。

**b)** 设 $\mu$ 是 G 上的一个 Haar 测度。证明：若 $\mu(\Delta)$ 有限，则子群 $G_{D}$ 是紧的。（设 K 是包含在 $\Delta$ 中的单位元的一个紧邻域；证明存在有限多个元素 $h_i \in G_D$，使得每个形如 $Kh$（$h \in G_D$）的集合都与某个 $Kh_i$ 相交；由此推出 $G_D$ 包含在诸 $K^{-1}K.h_i$ 的并中，从而是紧的。）

**c)** 设 $\nu$ 是 $W\backslash G$ 上在 $G$ 下不变的非零正测度。证明：若 $\nu(W\backslash G) < \infty$，则 $G_{D}$ 是紧的。

## 解答

a) 取 \(D\) 的非零正向量 \(d\)，则 \(\Delta=\{g:g d\in C\}\) 开，右乘 \(G_D\) 保持它。若 \(g_1,g_2\in\Delta\) 且 \(g_2=wg_1\)，则 \(g_2d\in C\cap wC\)，由基本室的自由性 \(w=1\)。故到左商 \(W\backslash G\) 的映射单射。

b) 取紧邻域 \(K\subset\Delta\)，Haar 测度 \(\mu(K)>0\)。幺模性使每个右平移 \(Kh\) 有相同测度，且 \(h\in G_D\) 时 \(Kh\subset\Delta\)。因此能选一族极大的两两不交 \(Kh_i\)，其个数至多 \(\mu(\Delta)/\mu(K)\)。每个 \(Kh\) 与某个 \(Kh_i\) 相交，故 \(G_D\subset\bigcup_i K^{-1}Kh_i\)。射线稳定子在 \(G\) 中闭（非零向量的正半射线在去掉零的空间中闭），因此 \(G_D\) 紧。

c) \(\nu\) 可按
\[
F\longmapsto \int_{W\backslash G}\sum_{w\in W} F(wg)\,d\nu([g])
\]
提升为非零右 Haar 测度。和对紧支集局部有限，因为 \(W\) 离散，且该式在右平移下不变；幺模性使它也是左 Haar 测度。对 \(\mathbf1_\Delta\) 应用此式（或用非负紧支近似），由 a) 每条轨道的和至多为 \(1\)，故 \(\mu(\Delta)\le\nu(W\backslash G)\)，按 b) 即得。

---
