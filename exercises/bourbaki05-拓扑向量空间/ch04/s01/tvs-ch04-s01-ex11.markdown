## 题面

设 E 是一个局部凸 Hausdorff 空间，$E'$ 是它的对偶，S 是由 E 的有界子集组成的一个覆盖；我们给 $E'$ 赋以 S-拓扑。证明：为使双线性型 $(x, x') \mapsto \langle x, x' \rangle$ 在 $E \times E'$ 上连续，必须且只需 E 的拓扑可由单个范数定义，且 S-拓扑是 $E'$ 上的强拓扑（参看 III, 第 37 页, 习题 2）。

## 解答

联合连续给出零邻域 $U\subset E$、$V\subset E'$，使 $|\langle x,u\rangle|\le1$ 对 $x\in U,u\in V$ 成立。取有限组 $S$ 中的集合及其适当倍数，使其并的闭绝对凸包 $B$ 满足 $B^\circ\subset V$；这是因为 $V$ 是 $\mathfrak S$ 拓扑邻域。$B$ 仍有界，由双极定理 $U\subset B^{\circ\circ}=B$。因此 $E$ 有有界零邻域，其闭绝对凸版本的 Minkowski 泛函为定义原拓扑的范数。既然 $U$ 吸收这个范数的单位球，$V$ 上对 $U$ 的配对一致有界意味着对偶算子范数在 $V$ 上有界，从而在 $\mathfrak S$ 拓扑下连续。该范数定义 $E'$ 的强拓扑，而 $\mathfrak S$ 拓扑原来就不比强拓扑强，所以二者相等。

反向，赋予 $E$ 所给范数、$E'$ 对偶范数，则 $|\langle x,u\rangle|\le\|x\|\|u\|'$ 直接给联合连续。

---
