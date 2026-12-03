## 题面

**a)** 设 T 为局部紧空间，ν 为 T 上的正测度，I 为 R 的区间，μ 为 I 上的正测度。设 A 为乘积 I × T 的一个子集，满足：1° 对每个 x ∈ I，A 在 x 处的截面 A(x) ⊂ T 是 ν-可测的；2° 关系 x ≤ y 蕴含 A(x) ⊂ A(y)。证明 A 是 (μ ⊗ ν)-可测的。（化归于 I 与 T 紧且 μ 弥散的情形；考察 I 的点的递增序列 (xi)0≤i≤n，x0 与 xn 为 I 的端点，使对 0 ≤ i ≤ n-1 有 μ([xi, xi+1]) ≤ ε，然后作 I × T 的两个子集 B, C，关于 λ = μ ⊗ ν 可测，使 B ⊂ A ⊂ C 且 λ(C - B) ≤ εν(t)。）

**b)** 由 a) 推出：若 $f$ 是定义在 $\mathrm{I} \times \mathrm{T}$ 上的数值函数，满足：$1^{\circ}$ 对每个 $x \in \mathrm{I}$，$t \mapsto f(x, t)$ 是 $\nu$ -可测的，且 $2^{\circ}$ 对每个 $t \in \mathrm{T}$，$x \mapsto f(x, t)$ 是递增的，则 $f$ 是 $(\mu \otimes \nu)$ -可测的。

**c)** 设 $g$ 为定义在 $I \times T$ 上的数值函数，满足：$1^{\circ}$ 对每个 $x \in I$，$t \mapsto g(x, t)$ 是 $\nu$ -可测的；$2^{\circ}$ 对每个 $t \in T$，$x \mapsto g(x, t)$ 是单调的。由 $b$ 推出 $g$ 是 $(\mu \otimes \nu)$ -可测的。（设 $T_1 \subset T$ 为 $t \in T$ 中使映射 $x \mapsto g(x, t)$ 递增者所成的集；证明 $T_1$ 是 $\nu$ -可测的。为此，对每对有理数 $(r_1, r_2)$（属于 $I$ 且满足 $r_1 \leqslant r_2$），考察 $D_{r_1, r_2}$，即由点 $t \in T$ 所成的集，其中 $g(r_1, t) \leqslant g(r_2, t)$，并把 $T_1$ 表为诸集 $D_{r_1, r_2}$ 的交。）

## 解答

---
