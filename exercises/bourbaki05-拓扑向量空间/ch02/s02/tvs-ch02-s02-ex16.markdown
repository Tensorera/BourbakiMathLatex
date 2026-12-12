## 题面

设 A、B 是 Hausdorff 拓扑向量空间 E 的两个闭凸子集。再设 B 是局部紧的，且 $C_A \cap C_B = \{0\}$。证明：A - B 在 E 中是闭的。（设 $b \in B$，并设 W 是 E 中 0 的一个闭邻域，使 $B \cap (b + W)$ 是紧的。设 $c \in \overline{A - B}$；对 E 中 0 的每个邻域 V，考察集 $M_V$——由 $y \in B$ 中使 $A \cap (c + y + V) \neq \emptyset$ 的那些 y 组成。分两种情形讨论：或者存在一个 V 使 $M_V$ 相对紧，或者不存在这样的 V；在第二种情形，考察由诸集 $P_{V,n} = M_V \cap \complement (b + nW)$ 组成的滤子基，其中 V 取遍 E 中 0 的闭邻域所成之集，n 取遍 N；作以 b 为顶点、由 $P_{V,n}$ 生成的锥，以及它与 $b + W$ 的边界的交。）

## 解答

空集情形显然。取 $c\in\overline{A-B}$，取 $b\in B$ 及均衡开零邻域 $U$，使 $K=B\cap(b+\overline U)$ 紧。对任意零邻域 $V$，令 $M_V=\{y\in B:\exists x\in A,\ x-y-c\in V\}$。

若存在 $V,n$ 使 $M_V\subset b+n\overline U$，则当 $V'\subset V$ 时可以选择 $y_{V'}\in M_{V'}$、$x_{V'}-y_{V'}-c\in V'$。由凸性，$B\cap(b+n\overline U)\subset b+n(K-b)$，故该网有子网 $y_{V'}\to y\in B$；于是 $x_{V'}\to c+y\in A$，给出 $c\in A-B$。

否则对每对 $(V,n)$ 选 $y_{V,n}\in M_V\setminus(b+n\overline U)$ 和相应的 $x_{V,n}\in A$，按 $V$ 缩小、$n$ 增大成网。沿从 $b$ 到 $y_{V,n}$ 的线段取其首次离开 $b+U$ 的点 $b+t_{V,n}(y_{V,n}-b)\in K\cap(b+\partial U)$，其中 $0<t_{V,n}\le1/n$。紧性给出一个子网使 $t_{V,n}(y_{V,n}-b)\to v\in\partial U$，故 $v\ne0$。对任意 $\lambda\ge0$，由凸性及 $\lambda t_{V,n}\le1$ 最终成立，得 $b+\lambda v\in B$。固定 $a\in A$，同时有
$$
t_{V,n}(x_{V,n}-a)=t_{V,n}(y_{V,n}-b)+t_{V,n}(c+b-a+(x_{V,n}-y_{V,n}-c))\longrightarrow v.
$$
同理 $a+\lambda v\in A$。故 $v\in C_A\cap C_B$，与假设矛盾。

---
