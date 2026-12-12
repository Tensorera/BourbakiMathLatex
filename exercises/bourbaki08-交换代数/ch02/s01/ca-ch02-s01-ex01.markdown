## 题面

**第 1 题** ¶

(a) 证明群 G 不能是两个异于 G 的子群的并。证明对每个至少含两个元素的集合 I，交换群 $G = \mathbf{F}_{2}^{(I)}$ 是三个异于 G 的子群的并。

**(b)** 设 $(\mathbf{H}_i)_{i\in I}$ 是群 $G$ 的子群的一个有限族，使得每个 $\mathbf{H}_i$ 都是 $G$ 的无限指数子群。证明 $G$ 不能是诸 $\mathbf{H}_i$ 的有限多个左陪集的并。（对 $I$ 中元素的个数用归纳法论证；若存在两个不同的指标 $i,j$ 使指数 $(\mathbf{H}_i:(\mathbf{H}_i\cap \mathbf{H}_j))$ 有限，则可删去 $\mathbf{H}_i$ ；反之，若 $\mathbf{H}_i\cap \mathbf{H}_j$ 在 $\mathbf{H}_i$ 中都有无限指数（对每对不同指标 $(i,j)$ ），则取一个指标 $k$ ，使 $\mathbf{H}_k$ 在诸 $\mathbf{H}_i$ 所成的集合中为极大，并证明 $\mathbf{H}_k$ 是诸 $\mathbf{H}_k\cap \mathbf{H}_i$ （其中 $i\neq k$ ）的有限多个左陪集的并。）

**(c)** 给出一个交换环 A 及其理想 $a, b_{1}, b_{2}, b_{3}$ 的例子，使得 $a \notin b_{i} (i = 1, 2, 3)$ ，但 $a = \bigcup_{i} b_{i}$ （利用 (a)）。

## 解答

**(a)** 若 $H,K$ 是两个真子群，且其中一个包含另一个，其并仍是真子群。否则取 $h\in H\setminus K$、$k\in K\setminus H$；若 $hk$ 落在任一子群中，消去相应因子便产生矛盾，所以 $hk\notin H\cup K$。另一方面，从 $I$ 中选两个坐标，投影 $\mathbb F_2^{(I)}\to\mathbb F_2^2$ 是满射。而 $\mathbb F_2^2$ 是三条不同一维子空间的并，因此取它们的原像即得三真子群的覆盖。

**(b)** 对不同子群的个数归纳。若存在 $i\ne j$ 使 $H_i\cap H_j$ 在 $H_i$ 中指数有限，则每个给定的 $H_i$ 左陪集可由有限个 $H_j$ 左陪集覆盖。若原覆盖成立，替换后便由更少种子群的陪集覆盖，违反归纳假设。否则各个交在相应子群内均无限指数。固定 $k$ 并选取一个 $H_k$ 左陪集 $gH_k$，使它避开覆盖中所有给定的 $H_k$ 左陪集，这由 $[G:H_k]=\infty$ 保证。若给定 $H_i$ 左陪集与 $gH_k$ 相交，取交中一点 $u$，则该交恰为 $u(H_i\cap H_k)$。整体左乘 $g^{-1}$，便把覆盖限制成 $H_k$ 由有限个其他 $H_i\cap H_k$ 的左陪集覆盖，仍违反归纳假设。起始情形是一种无限指数子群的有限个陪集不能覆盖全群。

**(c)** 取 $A=\mathbb F_2[X,Y]/(X,Y)^2$，$\mathfrak a=(\bar X,\bar Y)$。它是二维 $\mathbb F_2$-空间，且 $\mathfrak a^2=0$，所以其中任一向量子空间都是 $A$ 的理想。取 $\mathfrak b_1,\mathfrak b_2,\mathfrak b_3$ 为它的三条直线，即得 $\mathfrak a=\bigcup_i\mathfrak b_i$，而 $\mathfrak a$ 不包含于任一 $\mathfrak b_i$。

---
