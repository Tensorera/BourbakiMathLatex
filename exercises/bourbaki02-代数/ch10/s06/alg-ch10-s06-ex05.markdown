## 题面

设 X 是一个集合， $G = F(X)$ 为构造在 X 上的自由群，M 是一个 $Z^{(G)}$ -模。证明群 $H^q(G, M)$ 和 $H_q(G, M)$ 对 $q \geqslant 2$ 为零（使用练习 4）。

## 解答

按第 4 题，自由群 $G$ 的增广理想 $I_G$ 是自由左 $\mathbb Z[G]$-模，所以
$$
0\longrightarrow I_G\longrightarrow\mathbb Z[G]\longrightarrow\mathbb Z\longrightarrow0
$$
是长度一的平凡左模投射分解。反自同构 $g\mapsto g^{-1}$ 把它变成平凡右模的长度一投射分解。用前者计算 $\operatorname{Ext}_{\mathbb Z[G]}^q(\mathbb Z,M)$，用后者计算 $\operatorname{Tor}_q^{\mathbb Z[G]}(\mathbb Z,M)$，两个复形在 $q\ge2$ 都为零。

---
