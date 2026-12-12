## 题面

¶ 设 $\mathbf{X} = \mathbf{R}^n$，$\mathbf{M}$ 是 $\mathbf{X}$ 的闭子集。点 $x \in \mathbf{M}$ 称为线性可达的，如果存在点 $y \in \mathbf{X} - \mathbf{M}$，使以 $x, y$ 为端点的开线段包含于 $\mathbf{X} - \mathbf{M}$。试证集 $\mathbf{L} \subset \mathbf{M}$（由 $\mathbf{M}$ 的线性可达点组成）是苏斯林集。[设 $d(x, y)$ 是 $\mathbf{X}$ 中的欧氏度量，对每个 $z \in \mathbf{X}$，令 $f_z(x, y) = d(x, z) + d(z, y) - d(x, y)$。注意所有 $(x, y, z) \in \mathbf{X} \times \mathbf{X} \times \mathbf{X}$ 中使 $x \in \mathbf{M}, y \in \mathbf{X} - \mathbf{M}, z \in \mathbf{M}, z \neq x$ 且 $f_z(x, y) = 0$ 者组成的集是紧集的可数并，因而它在前两个因子的乘积上的投影也是紧集的可数并。]

## 解答

若 $M$ 为空或等于全空间，结论显然。设 $T$ 为所有 $(x,y,z)$ 满足 $x,z\in M$、$y\notin M$、$z\ne x$，且
\[
d(x,z)+d(z,y)-d(x,y)=0
\]
的三元组集。等式因三角等式成立当且仅当 $z$ 落在闭线段 $[x,y]$ 上；又 $y\notin M$，故这样的 $z$ 恰是开线段遇到 $M$ 的见证。$T$ 是闭条件和开条件的有限交，且欧氏空间的开集为 $F_\sigma$，所以 $T$ 为 $F_\sigma$。欧氏空间每个闭子集都是紧集的可数并，故 $T$ 亦然。投影到 $(x,y)$ 保持紧性，于是其像仍是紧集的可数并，特别地为 $F_\sigma$。从 $M\times(\mathbb R^n\setminus M)$ 去掉该像，得到所有合格点对；这是欧氏积中 $G_\delta$，故为波兰空间。其第一投影就是线性可达点集 $L$，所以 $L$ 为苏斯林集。

---
