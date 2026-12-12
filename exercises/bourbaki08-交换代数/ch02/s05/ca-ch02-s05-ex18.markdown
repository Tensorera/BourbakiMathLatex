## 题面

**第 18 题** ¶

设 A 是一个环，P 是一个忠实的有限生成投射 A-模，B 是 A-代数 $\operatorname{End}_{\mathbf{A}}(\mathbf{P})$ ，E 是一个左 B-模，F 是 A-模 $\operatorname{Hom}_{\mathbf{B}}(\mathbf{P}, \mathbf{E})$ 。证明典范同态

$$
\beta \colon \mathrm{P} \otimes_ {\mathbf {A}} \mathrm{F} \rightarrow \mathrm{E}
$$

（它在《代数》第 VIII 章 § 1 第 4 节中定义）是双射。（按习题 17 (c) 的方式归结到 A 是局部环的情形；这时应用《代数》第 VIII 章 § 1 习题 9，并注意 $\mathbf{F}^n$ 与 $\operatorname{Hom}_{\mathbf{B}}(\mathbf{P}, \mathbf{E}^n)$ 是典范同构的 A-模。）

证明存在 F 的子 A-模组成的集合到 E 的子 B-模组成的集合上的一个严格递增双射（方法同上）。

## 解答

$\beta$ 是求值映射 $p\otimes f\mapsto f(p)$。由第 17 题 (b)，$P$ 是有限生成投射左 $B$-模，所以 $\operatorname{Hom}_B(P,E)$ 与 $A$ 的中央局部化交换。故可在每个极大理想处检验。局部时 $P=A^n$ 且 $B=\mathbf M_n(A)$，$n>0$。写 $E_{ij}$ 为矩阵单位。在 $e_1$ 处求值给
$$
\operatorname{Hom}_B(A^n,E)\simeq E_{11}E,
$$
逆映射将 $y\in E_{11}E$ 送到 $e_i\mapsto E_{i1}y$（矩阵单位关系验证 $B$-线性）。于是求值变成 $e_i\otimes y\mapsto E_{i1}y$，逆为 $z\mapsto\sum_i e_i\otimes E_{1i}z$。所以局部以及全局皆为同构。

对 $F_0\subseteq F$，以 $\beta(P\otimes_A F_0)$ 对应 $E$ 的子 $B$-模；因 $P$ 平坦，张量包含确为单射。反向对 $E_0\subseteq E$ 取 $\operatorname{Hom}_B(P,E_0)\subseteq F$。求值同构应用到 $E_0$ 说明这一复合返回 $E_0$。另一复合可按上段局部计算：$E_{11}$ 作用到 $\beta(A^n\otimes F_0)$ 的像恰是 $F_0$ 在 $E_{11}E$ 中的像。因此全局亦返回 $F_0$。这些映射都保持包含且互为逆，故严格递增。

---
