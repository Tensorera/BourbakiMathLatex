## 题面

**a)** 证明：在拓扑向量空间中，每个有内点的凸集，其边界都是无处稠密的（利用 II, 第 14 页, prop. 16）。

**b)** 在 Hausdorff 拓扑向量空间 E 中，设 A 是一个有内点的闭凸集，H 是包含 A 的一个内点的闭超平面。证明：H 与 A 的边界 F 的交是一个相对于 F 无处稠密的集（为证在 $\mathbf{H} \cap \mathbf{F}$ 的每一点的每个邻域中都存在不属于 H 的 F 的点，化归到 E 为 2 维的情形）。

## 解答

**a)** 取 $a\in\operatorname{int}A$。任给 $x\in\overline A$ 和 $0\le t<1$，有 $(1-t)a+t x\in\operatorname{int}A$：若 $x_j\in A$ 趋于 $x$，则该点可表示成 $t x_j$ 与取自 $a$ 附近某个开邻域之点的凸组合，并且系数 $1-t>0$，故属于 $A$ 的一个开子集。因此 $\overline{\operatorname{int}A}=\overline A$，闭集 $\partial A$ 无内点。

**b)** 取 $a\in H\cap\operatorname{int}A$ 为原点。闭凸邻域 $A$ 的 Minkowski 泛函 $p$ 连续（由子线性和在零邻域有界），且 $\partial A=\{p=1\}$。给定 $x\in H\cap\partial A$，取 $v\notin H$。对足够小的非零 $t$，$p(x+tv)>0$，并且
$$
(x+tv)/p(x+tv)\in\partial A\setminus H,\qquad
(x+tv)/p(x+tv)\longrightarrow x.
$$
故 $H\cap\partial A$ 在 $\partial A$ 中无内点；它相对闭，故无处稠密。

---
