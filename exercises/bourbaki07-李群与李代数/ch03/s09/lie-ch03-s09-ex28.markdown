## 题面

**第 28 题** ¶

(a) 设 k 是特征为 0 的交换域，L 是 k 上的 n 维李代数，$L_{1}$ 是一个 $(n-1)$ 维子代数，不含 L 的非零理想，且 $a_{0}$ 是 L 中不属于 $L_{1}$ 的元素。对于 $i=2,3,\ldots$，递归定义 $L_{i}$ 为所有 $x\in L_{i-1}$ 且满足 $[x,a_{0}]\in L_{i-1}$ 的元素组成的集合；记 $L_{i}=L$ 对于 $i\leqslant0$。证明 $[L_{0},L_{i}]\subset L_{i+j}$（对 $i+j$ 归纳），然后证明对于 $0\leqslant i\leqslant n$，$L_{i}$ 是 L 的余维为 i 的子代数（对 i 归纳）。

**(b)** 对于 0 < i < n，在 $L_{i}$ 中选取元素 $a_{i}$，使其不属于 $L_{i+1}$ 且满足 $[a_{0}, a_{i}] \equiv ia_{i-1} \pmod{L_{i}}$。证明，对按字典序排列的有序对 $(i, j)$ 归纳，对于 $0 \leqslant i < j < n$、$i + j - 1 < n$，有

$$
[ a _ {i}, a _ {j} ] \equiv (j - i) a _ {i + j - 1} (\mathrm{mod}. \mathrm{L} _ {i + j}).
$$

**(c)** 推出 L 或为 1 维，或为 2 维且非交换，或同构于 $\mathfrak{sl}(2,k)$。

**(d)** 设 A 是有限维实李代数。若 A 的子代数 B 存在满足 $B_{1} \supset B$ 且 dim $B_{1} = \dim B + 1$ 的子代数，则称 B 可扩张。记 $R'(A)$ 为 A 的所有不可扩张子代数的交。记 $R(A)$ 为 A 的最大理想，使其作为 A-模具有一个所有商模维数均为 1 的合成列。

证明 $\mathbf{R}'(\mathbf{A})$ 是 $\mathbf{A}$ 的特征理想。（注意 $\mathbf{R}'(\mathbf{A})$ 在 $\operatorname{Aut}(\mathbf{A})$ 下稳定。）

**(e)** 证明 $\mathbf{R}'(\mathbf{A})\supset \mathbf{R}(\mathbf{A})$，且 $\mathrm{R}'(\mathrm{A} / \mathrm{R}(\mathrm{A})) = \mathrm{R}'(\mathrm{A}) / \mathrm{R}(\mathrm{A})$。

**(f)** 证明若 B 是 A 的子代数，则 R'(B) ⊃ R'(A) ∩ B。

**(g)** 若 A 可解，则 $\mathrm{R}^{\prime}(\mathrm{A}) = \mathrm{R}(\mathrm{A})$。（根据 (e)，可假设 $\mathrm{R}(\mathrm{A}) = \{0\}$。设 $\mathrm{R}^{\prime}(\mathrm{A}) \neq \{0\}$。由 (d)，存在包含于 $\mathrm{R}^{\prime}(\mathrm{A})$ 中的 A 的极小非零理想 I。利用 (f) 及第 I 章 §5 定理 1 的推论 1，证明 dim I = 1，从而得到矛盾。）

**(h)** 设 P 是 $\mathrm{R}^{\prime}(\mathrm{A})$ 的根基，B 是 A 的半单子代数，且 $C = P + B$ 根据 (d) 是 A 的子代数。利用 (f)，证明相对于 P 的适当基，$ad_{P}B$ 可表示为三角形。推出 $[P, B] = \{0\}$。

$(k)$ R(A) 是 $\mathrm{R}'(\mathrm{A})$ 的根基。（使用 $(e)$、$(f)$、$(g)$、$(h)$ 以及 A 的 Levi 分解。）设 $\mathrm{R}'(\mathrm{A}) = \mathrm{R}(\mathrm{A}) \oplus \mathrm{T}$ 是 $\mathrm{R}'(\mathrm{A})$ 的 Levi 分解。根据 $(h)$，$\mathrm{R}'(\mathrm{A}) = \mathrm{R}(\mathrm{A}) \times \mathrm{T}$。于是 $\mathrm{R}(\mathrm{T}) = \{0\}$。将 $(c)$ 应用于 T 的单因子，推出 $\mathrm{T} = \{0\}$。因此已经证明 $\mathrm{R}(\mathrm{A}) = \mathrm{R}'(\mathrm{A})$。

**(l)** 设 G 是李代数为 A 的连通实李群。令 $\mathcal{S}(G)$ 为 G 的子群 N 的集合，其中存在具有下列性质的递减子群序列 $(\mathrm{N}_m, \mathrm{N}_{m-1}, \ldots, \mathrm{N}_0)$：$\mathrm{N}_m = \mathrm{N}$，$\mathrm{N}_0 = \{\varepsilon\}$，每个 $\mathrm{N}_i$ 都是 G 的正规连通李子群，且 $\dim \mathrm{N}_i / \mathrm{N}_{i-1} = 1$ 对所有 $i > 0$ 成立。证明，李代数为 R(A) 的 G 的积分子群 R(G) 是 $\mathcal{S}(G)$ 的最大元。（对 $\dim \mathrm{R(A)}$ 归纳。设 I 是 A 的 1 维理想，N 是 G 中相应的积分子群。对 N 取商。若 N 不闭，使用 § 6 的练习 21 (a)。）

**(m)** 若 G 的李子群 H 存在满足 $H_{1} \supset H$ 且 $\dim H_{1} = \dim H + 1$ 的李子群，则称 H 可扩张。记 $R'(G)$ 为 G 的所有不可扩张连通李子群的交。

设 B 是 A 的不可扩张子代数。证明 G 中相应的积分子群是闭的。（使用命题 5。）推出

$$
\mathrm{L} (\mathrm{R} ^ {\prime} (\mathrm{G})) \subset \mathrm{R} (\mathrm{A}).
$$

从而 $\mathrm{R}^{\prime}(\mathrm{G})\subset\mathrm{R}(\mathrm{G})$。

**(n)** 证明 $\mathrm{R}(\mathrm{G}) = \mathrm{R}'(\mathrm{G})$。（将其化归为 $\mathrm{R}'(\mathrm{G}) = \{e\}$ 的情形。然后使用 §6 的练习 22。）†

## 解答

---
