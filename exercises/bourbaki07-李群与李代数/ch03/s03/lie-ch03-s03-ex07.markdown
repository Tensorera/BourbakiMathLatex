## 题面

**第 7 题**

**(a)** 令 G 为范数为 1 的四元数集合. 这是实李群 $\mathbf{H}^*$ 的李子群, 同胚于 $\mathbf{S}_3$, 因而单连通, 参见《一般拓扑》第 XI 章.

**(b)** 设 E 是纯四元数组成的实向量空间, 通过下式与 $\mathbf{R}^3$ 对应

$$
(x, y, z) \mapsto x i + y j + z k.
$$

对所有 $g \in \mathbf{G}$, 定义  的自同构 $\rho(g)$, 使 $\mathbf{E}$$\rho(g)q = ggg^{-1}$ . 证明 $\rho$ 是从李群 $\mathbf{G}$ 到实李群 $\mathbf{SO}(3, \mathbf{R})$ 的满射态射, 核为 $\{1, -1\}$ . 推出李群 $\mathbf{SO}(3, \mathbf{R})$ 同构于李群 $G / \{1, -1\}$ .

**(c)** 将 $\mathbf{C}$ 与  的子域 $\mathbf{R} + \mathbf{R}i$ 对应. 映射 $\mathbf{H}$$(\lambda, q) \mapsto q\lambda$ 将 $\mathbf{C} \times \mathbf{H}$ 映到 $\mathbf{H}$, 使 $\mathbf{H}$ 成为复向量空间; 通过选取基 $\mathbf{C}$, 它与 $\mathbf{C}^2$ 对应. 对所有 $(1, j)$$g \in \mathbf{G}$, 令 $\sigma(g)$ 为由 $\sigma(g)q = gq$ 定义的该向量空间的自同构. 证明 $\sigma$ 是从实李群 G 到实李群 $\mathbf{SU}(2, \mathbf{C})$ 的同构. 因而由 $(a)$, 后者是单连通的.

**(d)** 对于 $(q_{1}, q_{2}) \in \mathbf{G} \times \mathbf{G}$, 令 $\tau(q_{1}, q_{2})$ 为从  到自身的映射 $q \mapsto q_{1}q\bar{q}_{2}$. 证明 $\mathbf{H} = \mathbf{R}^{4}$$\tau$ 是从实李群 $\mathrm{G} \times \mathrm{G}$ 到实李群 $\mathbf{SO}(4, \mathbf{R})$ 的满射态射, 核为 $\mathrm{N} = \{(1, 1), (-1, -1)\}$, 因而 $\mathbf{SO}(4, \mathbf{R})$ 同构于 $(\mathrm{G} \times \mathrm{G}) / \mathrm{N}$ .

## 解答

**(a)** 四元数的模相乘，范数一集合因此是乘法群，也是 $\mathbb R^4$ 的单位球面。它是解析子流形，且是 $\mathbb H^\times$ 的李子群。球面 $S^3$ 单连通。

**(b)** 应读作 $\rho(g)q=gqg^{-1}$。四元数共轭关系表明此变换保持纯四元数空间，并保持模。它是实解析群态射，$G$ 连通，所以在该空间上保定向。其核是与所有纯四元数交换的单位四元数，即实数 $\pm1$（只需同时与 $i,j$ 交换）。实维数等于 $\mathrm{SO}(3,\mathbb R)$ 的维数三，故切映射可逆。像为开子群，由 $\mathrm{SO}(3,\mathbb R)$ 连通性为全群，取商得所求同构。

**(c)** 以右复坐标写四元数为 $a+j b$，$a,b\in\mathbb C$。左乘与右复标量相交换，故为复线性。若 $g=a+j b$，它把基向量 $1,j$ 分别送到 $a+j b$、$-\bar b+j\bar a$，因此矩阵为
$$
\begin{pmatrix}a&-\bar b\\ b&\bar a\end{pmatrix}.
$$
这些矩阵当 $|a|^2+|b|^2=1$ 时正好遍历 $\mathrm{SU}(2)$，且反向从第一列取坐标即为解析映射。由左乘性质保持群乘法，故为李群同构；(a) 给出单连通性。

**(d)** $\tau(q_1,q_2)$ 保模，且连续依赖两个参数。两个因子分别左、右乘且彼此交换，右边取逆保证它整体为群态射。由连通性保定向。若在核中，应用到 $q=1$ 得 $q_1=q_2$，随后由 (b) 得公共值为 $\pm1$。也可直接证明满射：给定 $T\in\mathrm{SO}(4,\mathbb R)$，取 $a=T(1)\in G$，则 $L_{a^{-1}}T$ 固定 $1$，在其纯四元数正交补上是三维定向旋转。由 (b) 它是某个 $u$ 的共轭，故 $T=\tau(au,u)$。两群实维数都是六，有限核遂给出所说的商李群同构。

---
