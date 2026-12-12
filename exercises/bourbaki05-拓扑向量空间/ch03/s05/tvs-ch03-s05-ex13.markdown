## 题面

设 E、F、G 是三个拓扑向量空间，S（相应地，T）是 E（相应地，F）的有界子集的一个族。设 H 是从 $E \times F$ 到 G 中的 T-亚连续双线性映射所组成的向量空间。

**a)** 证明：在 H 上，对形如 $M \times N$ （其中 $M \in S$ 、$N \in T$ ）的集合的一致收敛拓扑与向量空间结构相容；这个拓扑称为 H 上的 $(\mathfrak{S}, \mathfrak{T})$ -拓扑。对每个映射 $u \in H$ ，令 $\tilde{u}$ 为连续映射 $x \mapsto u(x, .)$ （从 E 到 $\mathcal{L}_{\mathfrak{T}}(F; G)$ 中）。证明 $u \mapsto \tilde{u}$ 是从赋以 $(\mathfrak{S}, \mathfrak{T})$ -拓扑的空间 H 到空间 $\mathcal{L}_{\mathfrak{S}}(E; \mathcal{L}_{\mathfrak{T}}(F; G))$ 上的一个同构。

**b)** 设 L 是 H 的一个子集，使得对每一对 $(x, y) \in E \times F$ ，当 u 取遍 L 时的 $u(x, y)$ 全体所成的集在 G 中有界（H 的简单有界子集）。证明：若 E、F、G 是局部凸的，且 E 与 F 是 Hausdorff 的和拟完备的，则 L 在 H 中对 $(\mathfrak{S}, \mathfrak{T})$ -拓扑有界。

**c)** 设 E、F、G 是三个 Hausdorff 局部凸空间。若 E 是桶型的且 F 拟完备或桶型，则 H 的每个简单有界子集 L 都是 T-等度亚连续的（III, 第 47 页, 习题 7）。

$d$ ) 若 E 与 F 是桶型的，G 拟完备，且 $\mathfrak{S}$ 与 $\mathfrak{T}$ 分别是 E 与 F 的覆盖，则 H 对 $(\mathfrak{S},\mathfrak{T})$ -拓扑是 Hausdorff 的且拟完备的。

## 解答

**a)** 对 $u\in H$，$u(M,N)$ 有界。因为控制 $N$ 的 $\mathfrak T$ 亚连续性给 $E$ 中某个零邻域 $U$，使 $u(U,N)$ 进入任一指定目标零邻域，再用 $M$ 有界缩放。于是各 $M\times N$ 的一致收敛条件定义相容的向量拓扑。加法由目标零邻域的和控制，标量乘法由每个 $u(M,N)$ 有界和标量乘法的联合连续性控制。

由 $\mathfrak T$ 亚连续性，$\tilde u:x\mapsto u(x,\cdot)$ 连续线性，且 $\tilde u(M)$ 在一个目标零邻域中的控制恰等价于 $u(M\times N)$ 进入相应零邻域。因此 $u\mapsto\tilde u$ 为拓扑线性嵌入。若 $\mathfrak T$ 覆盖 $F$，目标上每个连续线性 $\ell:E\to\mathcal L_{\mathfrak T}(F;G)$ 产生的 $u(x,y)=\ell(x)(y)$ 分别连续。对 $x$ 的连续性来自 $y$ 处求值连续，对 $y$ 的连续性来自 $\ell(x)$ 的定义。并且 $\tilde u=\ell$，故 $u$ 亚连续，得到满射。只要求 $\mathfrak T$ 为任意族时，题文所说的满射不一定成立。例如 $\mathfrak T=\{\{0\}\}$、$F=G=\mathbf R$，使映射空间有平凡拓扑。任取定义域 $E$ 上不连续的代数线性型 $a$，$x\mapsto[y\mapsto a(x)y]$ 在这个平凡拓扑下连续，但对应双线性式不分别连续。准确的像是那些还满足各 $y$ 处复合连续的 $\ell$。

**b)** 给任意有界 $N\subset F$ 和固定 $x$，族 $\{u(x,\cdot):u\in L\}$ 逐点有界。把 $N$ 包入闭凸均衡有界圆盘，其度规空间由拟完备性为 Banach。限制这些线性映射到该 Banach 空间并对 $G$ 的每个连续半范数取范数商，再用 Banach–Steinhaus，知所有 $u(x,N)$ 的并有界。故族 $\{u(\cdot,y):u\in L,y\in N\}$ 对 $E$ 逐点有界。对 $E$ 的任一有界 $M$ 用同样的 Banach 圆盘论证，得到所有 $u(M,N)$ 的并有界。这正是所求的拓扑有界性。

**c)** 对每个固定 $x$，若 $F$ 拟完备，由 b) 的第一步知 $\bigcup_{u\in L}u(x,N)$ 有界。若 $F$ 桶型，直接对 $\{u(x,\cdot):u\in L\}$ 用一致有界原理，同样在任一有界 $N$ 上得到一致有界性。于是 $\{u(\cdot,y):u\in L,y\in N\}$ 在 $E$ 上逐点有界。$E$ 桶型，故该族等度连续。这就是 $\mathfrak T$ 等度亚连续。

**d)** 覆盖条件使拓扑检测每一对 $(x,y)$ 的值，所以 Hausdorff。设 $(u_i)$ 是其某个闭有界子集 $L$ 中的 Cauchy 网。对每个 $(x,y)$，像网有界并 Cauchy，由 $G$ 拟完备取极限 $u(x,y)$。逐点取极限得双线性。由 c) 及其交换变量的版本，$L$ 的两个方向都等度亚连续，而这些一致控制传给极限。由覆盖条件，也得到各固定变量的连续性。因此 $u\in H$。再由 Cauchy 性，让一个指标逐点趋于极限，可见在每个方块上均匀收敛。由 $L$ 闭，$u\in L$。这证明其拟完备性。

---
