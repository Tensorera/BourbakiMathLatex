## 题面

**第 5 题**

设 $\rho: A \to B$ 为诺特环的单同态，使 $B$ 成为有限型 $A$-代数。称 $B$ 在 $A$ 上的超越次数为 $d_A(B)$，其中 $d$ 是满足存在 $A$-代数单同态 $b: A[X_1, \ldots, X_d] \to B$ 的最大整数。a) 证明若 $\sigma: B \to C$ 满足与 $\rho$ 相同的假设，则有不等式

$$
\mathrm{d} _ {\mathbf {A}} (\mathbf {C}) \geqslant \mathrm{d} _ {\mathbf {A}} (\mathbf {B}) + \mathrm{d} _ {\mathbf {B}} (\mathbf {C}).
$$

**b)** 证明若 A、B 是整环，则 $d_{\mathbf{A}}(\mathbf{B})$ 等于 B 的分式域在 A 的分式域上的超越次数。此外，若在 a) 中假设 C 是整环，则有等式 $d_{\mathbf{A}}(\mathbf{C}) = d_{\mathbf{A}}(\mathbf{B}) + d_{\mathbf{B}}(\mathbf{C})$。

**c)** 证明若 B 是 A[v, $v^{-1}$ ] 的一个包含 A[v] 的子代数，其中 v 是不定元，则有 $d_{\mathbf{A}}(\mathbf{B}) = 1$。

## 解答

**a)** 取 $B$ 中的 $A$-代数独立组 $b_1,\ldots,b_r$，及 $C$ 中的 $B$-代数独立组 $c_1,\ldots,c_s$。若合并后有 $A$ 多项式关系，将其按 $c$ 的单项式展开，独立性迫使各系数在 $B$ 中为零；再用 $b$ 的独立性，原多项式为零。取最大组得不等式。

**b)** 对整环，$B$ 中元素在 $A$ 上独立当且仅当在 $\operatorname{Frac}(A)$ 上独立（清分母）。取 $B$ 的有限生成组，从其中择一个在分式域基上的极大独立子组；余生成元都代数于该组，故它是分式域的超越基。等式由分式域超越次数的塔式相加。

**c)** 下界由 $A[v]\subseteq B$。对上界取 $A$ 的一个极小素 $\mathfrak p$ 并局部化到 $A_{\mathfrak p}$。若 $A[X_1,X_2]\to B$ 单射，则此局部化仍单射。$A_{\mathfrak p}$ 为非零 Artin 局部环，取其底座中的 $c\ne0$。在剩余域的 Laurent 多项式环中，两像必代数相关。提升一条非零剩余域关系后再乘 $c$，它在源多项式环中仍非零（至少一个系数是单位的提升），在 $A_{\mathfrak p}[v^{\pm1}]$ 中却变零。故不能有两个独立元，得到等号。

---
