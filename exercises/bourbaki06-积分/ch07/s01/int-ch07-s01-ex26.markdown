## 题面

设 G 为局部紧群，μ 为 G 上的左 Haar 测度，k 为满足 ≥1 的整数，A 为可积集。证明，对每个 ε > 0，存在 G 中 e 的一个邻域 U，具有如下性质：对于 U 中含有 k 个元素的每个有限子集 S，满足 sS ⊂ A 的 s ∈ G 所成的集合的测度至少为 (1 - ε)μ(A)。（化归到 A 为紧集的情形，并取 U 使得

$$
\mu (\mathrm{AU}) \leqslant \left(1 - \frac {\varepsilon}{k - 1}\right) \mu (\mathrm{A}).
$$

对 G 的每个有限子集 H，置 $p(\mathrm{H}) = \operatorname{Card}(\mathrm{H})$，并置 $q(\mathrm{H}) = 1$（当 $\mathrm{H} \neq \emptyset$ 时），以及 $q(\mathrm{H}) = 0$（当 $\mathrm{H} = \emptyset$ 时）；通过计算积分

$$
\int_ {\mathbf {G}} p (\mathrm{A} \cap s \mathrm{S}) d s \quad \text { and } \quad \int_ {\mathbf {G}} q (\mathrm{A} \cap s \mathrm{S}) d s  ,
$$

证明：若 $h \leqslant k$，令 $\mathbf{M}_h$ 为 $s \in G$ 中满足 $\operatorname{Card}(\mathbf{A} \cap s\mathbf{S}) = h$ 的元素所成的集合，则

$$
\sum_ {h = 1} ^ {k} h \mu (\mathrm{M} _ {h}) = k \cdot \mu (\mathrm{A}) \quad \text { and } \quad \sum_ {h = 1} ^ {k} \mu (\mathrm{M} _ {h}) \leqslant \mu (\mathrm{AU}).
$$

由此推出 $\sum_{h=1}^{k-1} h\mu(M_h) \leqslant k\varepsilon \cdot \mu(A)$。

## 解答

---
