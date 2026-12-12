## 题面

证明若一致空间是 Kolmogoroff 空间（第一章 § 1 习题 2），则它是 Hausdorff 的。

## 解答

在一致空间中，若 $(x,y)$ 属于所有邻近集，则对每个对称邻近集 $V$ 都有 $y\in V(x)$、$x\in V(y)$，故二点不能由开集区分。Kolmogorov 性质因此保证不同的 $x,y$ 存在邻近集 $U$ 使 $(x,y)\notin U$。取对称 $V$ 满足 $V^2\subseteq U$。若 $V(x)\cap V(y)$ 非空，则 $x,y$ 经交点组成两步 $V$ 链，给出 $(x,y)\in U$，矛盾。所以 $x,y$ 有不交邻域，空间 Hausdorff。

---
