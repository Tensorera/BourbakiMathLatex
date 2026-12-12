## 题面

**a)** 设 A 是 Hausdorff 拓扑向量空间 E 的一个闭凸子集。若对某点 $x_0 \in \mathbf{A}$，存在 $\mathbf{V}$（$x_0$ 在 $\mathbf{E}$ 中的一个邻域），使 $\mathbf{V} \cap \mathbf{A}$ 是紧的，则证明 $\mathbf{A}$ 是局部紧的。由此推出：局部紧凸集在 $\mathbf{E}$ 中的闭包是局部紧的。

**b)** 设 A 是 E 中局部紧但非紧的闭凸集；证明：渐近锥（习题 14）不是单点集 $\{0\}$。

## 解答

**a)** 取开邻域 $U$ 包含 $x_0$ 且含于 $V$，记 $K=V\cap A$。任给 $y\in A$，取小的 $t>0$ 使 $h(y)\in U$，其中 $h(x)=(1-t)x_0+tx$ 是仿射同胚。$h(A)\subset A$ 且 $h(A)$ 闭，所以 $K\cap h(A)$ 是 $h(y)$ 在 $h(A)$ 中的紧邻域。拉回即得 $y$ 在 $A$ 中的紧邻域。

任一 Hausdorff 空间的局部紧子空间都在其闭包中开：若 $A\cap U$ 含于 $A$ 中的紧邻域 $K$，$U$ 为环境开集，则 $\overline A\cap U$ 含于闭集 $K$。因此局部紧凸集 $A$ 的闭包仍凸，且在 $A$ 中一点处有上述紧邻域。对闭包应用第一段便得结论。

**b)** 平移使 $0\in A$，选零点的均衡开邻域 $U$，使 $A\cap\overline U$ 紧。若 $A\subset nU$，则 $A\subset n(A\cap\overline U)$，由闭性会有 $A$ 紧。故可选 $x_n\in A\setminus nU$。沿 $[0,x_n/n]$ 取首次离开 $U$ 的点 $y_n=t_n x_n$，$0<t_n\le1/n$，则 $y_n\in A\cap\partial U$。该集紧，取收敛子网到 $y\in A\cap\partial U$，因此 $y\ne0$。每个固定 $t\ge0$ 都有 $t y_n\in A$ 最终成立（因为 $t t_n\le1$），故 $ty\in A$。第 14 题 a) 给出 $y\in C_A$。

---
