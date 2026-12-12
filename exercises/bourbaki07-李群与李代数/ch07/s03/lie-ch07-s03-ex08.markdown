## 题面

**第 8 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 $\mathfrak{g}$ 是李代数，$\mathfrak{a}$ 是 $\mathfrak{g}$ 的理想，$\mathfrak{h}$ 是 $\mathfrak{g}$ 的嘉当子代数，$\mathcal{C}_{\infty}\mathfrak{g}$ 是 $\mathfrak{g}$ 的升中心列之并。证明 $\mathfrak{a} \subset \mathfrak{h}$ 蕴涵 $\mathfrak{a} \subset \mathcal{C}_{\infty}\mathfrak{g}$ （换言之，$\mathcal{C}_{\infty}\mathfrak{g}$ 是 $\mathfrak{g}$ 中含于 $\mathfrak{h}$ 的最大理想）。（化归到 $k$ 代数闭的情形，并注意 $\mathfrak{a}$ 在 $\mathfrak{g}$ 的每个初等自同构下稳定；于是关系 $\mathfrak{a} \subset \mathfrak{h}$ 蕴涵 $\mathfrak{a}$ 含于 $\mathfrak{g}$ 的每个嘉当子代数；借助 §2 习题 15 得出结论。）

## 解答

扩到代数闭包；Cartan 子代数、理想和上中心列都与扩域相容（正规化子及中心列每一项均可由线性方程描述）。任一初等自同构是 $\exp(\operatorname{ad}x)$ 的有限乘积，其中伴随幂零。这些指数都保持理想 $\mathfrak a$。由于在代数闭域上 Cartan 子代数彼此初等共轭，$\mathfrak a\subseteq\mathfrak h$ 蕴含它包含在每个 Cartan 子代数中。由 §2 第 15 题，$\mathfrak a\subseteq\mathcal C_\infty\mathfrak g$，再下降至原域。反过来，上中心列的并本身是理想，且包含于每个 Cartan 子代数。因此它是 $\mathfrak h$ 所含的最大 $\mathfrak g$-理想。

---
