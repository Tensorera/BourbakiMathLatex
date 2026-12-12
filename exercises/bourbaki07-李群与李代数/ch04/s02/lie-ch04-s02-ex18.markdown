## 题面

**第 18 题**

令 $V_i$ 为由 $k^n$ 的基 $e_1, \ldots, e_i$ 张成的子空间（$1 \leqslant i \leqslant n - 1$）。

**a)** 证明 $G_{X}$ 是满足 $g \in G$ 且 $g(V_{i}) = V_{i}$ 时有 $s_{i} \notin X$ 的元素所成的集合。

**b)** 令 I 为与 Tits 系统 (G, B, N, S) 相关的建筑（习题 10 和 12）。证明将 I 的点 $g\mathbf{G}^{(i)}$（其中 $\mathbf{G}^{(i)}$ 表示 G 的子群 $G_{S-\{s_i\}}$，换言之是 $V_i$ 的稳定子群）关联到向量子空间 $g(V_i)$ 的映射 j，是从 I 到 $k^n$ 的满足 $\neq \{0\}$ 且 $\neq k^n$ 的向量子空间集合的双射，并与 G 的作用相容。

**c)** 设 E 为向量空间。E 的一个旗是 E 的向量子空间的集合，且按包含关系全序。证明 I 的元素 $a_{1}, \ldots, a_{k}$ 属于 I 的同一个面，当且仅当 $\{j(a_{1}), \ldots, j(a_{k})\}$ 是 $k^{n}$ 的一个旗。

**d)** 证明 G 在 $k^{n}$ 的一维向量子空间集上二重传递地作用。假设 $n \geqslant 2$，令 $N_{1}$ 为由交换 $e_{1}$ 和 $e_{2}$ 且固定其余 $e_{i}$ 的元素生成的 G 的子群。证明 $(\mathrm{G}, \mathrm{G}^{(1)}, \mathrm{N}_{1})$ 是 Weyl 群阶为 2 的 Tits 系统。

**e)** 假设 $k$ 可交换。置

$$
\mathrm{G} ^ {\prime} = \mathbf {S L} (n, k), \quad \mathrm{B} ^ {\prime} = \mathrm{G} ^ {\prime} \cap \mathrm{B}, \quad \mathrm{N} ^ {\prime} = \mathrm{G} ^ {\prime} \cap \mathrm{N} \text {and} \mathrm{T} ^ {\prime} = \mathrm{N} ^ {\prime} \cap \mathrm{B} ^ {\prime} = \mathrm{T} \cap \mathrm{G} ^ {\prime}.
$$

证明 $N^{\prime}/T^{\prime}$ 可以认作 $S_{n}$，且 $(G^{\prime}, B^{\prime}, N^{\prime}, S)$ 是一个 Tits 系统（按第 2 项的方法论证）。

## 解答

**a)** 正确的条件是固定所有 $s_i\notin X$ 对应的 $V_i$（中文把“若”倒置）。$B$ 固定整个标准旗，故某个双陪集 $BwB$ 是否固定指定 $V_i$，只依赖置换 $w$。置换保持 $\{1,\ldots,i\}$ 当且仅当属于 $\langle s_j:j\ne i\rangle$。对所有缺失的 $i$ 相交并使用标准抛物子群交公式，得到标签恰为 $W_X$。

**b)** $G^{(s_i)}$ 是 $V_i$ 的稳定子，故对应的陪集与 $i$ 维子空间一一对应。$G$ 对同维子空间传递，可将其基延拓为全空间的基。各维数互异，一起得到等变双射。

**c)** 任何同室顶点对应完整旗的部分，必按包含全序。反过来一条有限旗可选适配基，补为完整旗，从而属于一个室，所列顶点组成其面。

**d)** 两条不同直线各选一个非零向量，它们线性无关，可延拓为一个基；对另一对也这样做，用基变换得二重传递。直线集至少三条（例如 $\langle e_1\rangle,\langle e_2\rangle,\langle e_1+e_2\rangle$）。$G^{(s_1)}$ 是第一条的稳定子，给定置换矩阵交换前两条，故由习题 7 得秩一 Tits 系统。

**e)** 每个置换矩阵可乘对角矩阵将行列式改成 $1$，故 $N'/T'\simeq\mathfrak S_n$。对 $g\in\operatorname{SL}_n$ 的任一 $b_1 n b_2$ 分解，可选该 Weyl 元的 $n$ 在 $N'$，再插入对角矩阵及其逆，使两侧 $B$ 因子的行列式均为一。因此 $G'=B'N'B'$ 且双陪集是原双陪集与 $G'$ 的交，得到生成、正规及 (T3)。相邻位的初等三角剪切矩阵行列式一，被相邻反射代表共轭为非上三角，供 (T4)。

---
