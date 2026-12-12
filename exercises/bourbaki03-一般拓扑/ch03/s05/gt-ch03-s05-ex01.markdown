## 题面

设 $(x_{i})_{i\in I}$ 是完备豪斯多夫交换群 $G$ 中的一个可和族，并设 $\mathfrak{S}$ 是 $I$ 的子集所成的一个集，它关于关系 $\subset$ 有向，且构成 $I$ 的一个覆盖。试证 $\sum_{i\in I}x_{i} = \lim_{J}\sum_{i\in J}x_{i}$ ，其中极限是关于 $\mathfrak{S}$ 的截面滤子取的。

## 解答

记 \(s=\sum_{i\in I}x_i\)。可求和族的柯西判据表明，对任一 \(J\subset I\)，在 \(J\) 中取有限部分和也得到柯西网。由完备性，它有唯一极限 \(s_J=\sum_{i\in J}x_i\)。

给定零邻域 \(U\)，取闭零邻域 \(V\subset U\)，再取有限 \(H\subset I\)，使得每个有限 \(K\supset H\) 都有 \(\sum_{i\in K}x_i\in s+V\)。由 \(\mathfrak S\) 覆盖 \(I\) 且有向，存在 \(J_0\in\mathfrak S\) 包含 \(H\)。对任意 \(J\supset J_0\)，在 \(J\) 内取有限且包含 \(H\) 的 \(K\)。这些 \(K\) 在有限子集的有向集中共尾，故 \(s_J\in s+V\)，由此得到所求极限。

---
