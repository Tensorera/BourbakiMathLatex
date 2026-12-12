## 题面

设 $\mathbf{E}$ 是一个拓扑向量空间，带有由有界子集组成的一个集 $\mathfrak{S}$ 。设 $(\mathbf{G}_{\iota})_{\iota \in \mathbf{I}}$ 是一族拓扑向量空间，$\mathbf{F}$ 是一个向量空间（与 $\mathbf{E}$ 及诸 $\mathbf{G}_{\iota}$ 有相同的标量基域）；对每个 $\iota \in \mathbf{I}$ ，设 $g_{\iota}$ 是从 $\mathbf{F}$ 到 $\mathbf{G}_{\iota}$ 中的一个线性映射。假设在 $\mathbf{F}$ 上赋以使诸 $g_{\iota}$ 连续的最粗拓扑。 证明：$\mathfrak{S}$ -拓扑在 $\mathcal{L}(\mathbf{E};\mathbf{F})$ 上是使线性映射 $u\mapsto g_{\iota}\circ u$ （从 $\mathcal{L}(\mathbf{E};\mathbf{F})$ 到 $\mathcal{L}_{\mathfrak{S}}(\mathbf{E};\mathbf{G}_{\iota})$ 中）都连续的最粗拓扑。 特别地，若 $\mathrm{F} = \prod_{\iota \in \mathrm{I}}\mathrm{G}_{\iota}$ ，则乘积空间 $\prod_{\iota \in \mathrm{I}}\mathcal{L}_{\mathfrak{S}}(\mathbf{E};\mathbf{G}_{\iota})$ 典范地

等同于 $\mathcal{L}_{\mathfrak{S}}(\mathrm{E};\mathrm{F})$

## 解答

连续性的一向由练习 7 得到。反向，$F$ 中任一零邻域包含形如 $\bigcap_{j=1}^m g_{i_j}^{-1}(V_j)$ 的零邻域。所以对 $B\in\mathfrak S$，把 $u(B)$ 控制在这个交中，等价于同时把 $(g_{i_j}\circ u)(B)$ 控制在 $V_j$ 中。由此所有 $\mathfrak S$ 零邻域都是有限多个所述映射的逆像条件的邻域，证明最粗性。若 $F$ 为乘积，连续线性映射恰由一族连续坐标映射唯一确定。用其投影作 $g_i$，上述最粗性便给出典范的乘积同构。

---
