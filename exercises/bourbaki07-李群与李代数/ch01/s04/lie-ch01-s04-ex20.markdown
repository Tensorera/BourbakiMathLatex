## 题面

**第 20 题** ¶

第 4 节的约定除非另有说明均有效。

令 g 为李代数，U 为其包络代数。

**(a)** 令$\mathfrak{g}'$为$\mathfrak{g}$的理想，$\mathrm{U}' \subset \mathrm{U}$为其包络代数，$x \in \mathfrak{g}$以及$a_1, \ldots, a_n$为 U 中的元素。假设$a_i = x$对指标$j_1, \ldots, j_n$成立，并且$a_i \in \mathrm{U}'$对其他指标成立（令$k_1, \ldots, k_q$为这些指标，且满足$k_1 < k_2 < \cdots < k_q$）。那么$a_1 a_2 \ldots a_n - x^p a_{k_1}a_{k_2} \ldots a_{k_q}$是形如$x^p b$的项之和，其中$b \in \mathrm{U}'$且$p' < p$。（对$p$作归纳。）

**(b)** 此后设 g 为幂零李代数，K 的特征为 0。令 g' 为 g 中余维 1 的理想，U' 为其包络代数，x 为 g 中不属于 g' 的元素，U₀（分别为 U₀'）为 U（分别为 U'）中被 g 的一组导子 b 湮灭的子代数（这些导子延拓为 U 的导子，并将 g 映入 g'）。假设 U₀ 包含于 U 的中心且 U₀ ≠ U'。证明存在 a₁ ∈ U₀'、a₂ ∈ U'，使得 a₁ ≠ 0 且 a = xa₁ + a₂ ∈ U₀。（令 xᵐbₘ + xᵐ⁻¹bₘ₋₁ + ⋯ + b₀ ∈ U₀，其中 bₘ、…、b₀ 属于 U'，且 m>0，bₘ ≠ 0。利用⟨a⟩证明：对 g 的每个导子 D ∈ b，都有 Dbₘ = 0，m(Dx)bₘ + Dbₘ₋₁ = 0，从而 D(mxbₘ + bₘ₋₁) = 0。）证明 U₀ 包含于其分式域中的代数 K[a, a₁⁻¹, U₀']，该代数由 a、a₁⁻¹、U₀' 生成（可由 § 2 定理 1 的推论 7 构造）。推出 U₀ 的分式域是由 a 和 U₀' 生成的域。证明 a 在 K(U₀') 上超越。

**(c)** 令$\{0\} = \mathfrak{g}_0 \subset \mathfrak{g}_1 \subset \cdots \subset \mathfrak{g}_n = \mathfrak{g}$为$\mathfrak{g}$的维数分别为$0, 1, \ldots, n$的理想序列。令$x_j$为$\mathfrak{g}_j$中不属于$\mathfrak{g}_{j-1}$的元素。令$j_1 < j_2 < \cdots < j_n$为满足以下条件的指标$j$：存在$\mathrm{U}^j$（$\mathfrak{g}_j$的包络代数）中的$\mathrm{U}_0$（$\mathrm{U}$的中心），它不属于$\mathrm{U}^{j-1}$。根据 (b)，存在$a_{j_1} \in \mathrm{U}_0 \cap \mathrm{U}^{j_1}$和$a_{j_2} \in \mathrm{U}^{j_2-1}$，满足$a_{j_1} \neq 0$且$a_j = x_j a_{j_1} + a_{j_2} \in \mathrm{U}_0 \cap \mathrm{U}^{j}$。对$n$作归纳证明：

$$
\mathrm{U} _ {0} \subset \mathrm{K} [ a _ {j _ {1}}, \dots , a _ {j _ {q}}, a _ {j _ {1}} ^ {- 1}, \dots , a _ {j _ {q}} ^ {- 1} ]
$$

并且$U_{0}$的分式域由代数独立元$a_{j_{1}},\ldots,a_{j_{q}}$生成。特别地，U 中心的分式域是 K 的纯超越扩张。

## 解答

---
