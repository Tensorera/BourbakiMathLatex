## 题面

**第 8 题**

设 A 为诺特环，且 B 为多项式环 A[T] 的分次子-A-代数。

**a)** 证明有不等式

$$
\dim (\mathbf {A}) \leqslant \dim (\mathbf {B}) \leqslant \dim (\mathbf {A}) + 1.
$$

**b)** 设 $B_{i}$ 为 $b \in A$ 中满足 $bT^{i} \in B$ 的元素的集合。证明若有 $\dim(B) = \dim(A)$，则存在正整数 k，使得对于所有 $i \geqslant k$，$B_{i}$ 都包含于 A 的极小素理想的交中。

## 解答

**a)** 取常数项给 $B\twoheadrightarrow A$，故下界成立。为证上界，只须考虑任何有限长度的素链：在链的每次严格包含中选一个见证元素，取这些元素生成的有限型 $A$-子代数 $B'$。原链收缩到 $B'$ 仍严格。对于 $A$ 的每个极小素 $\mathfrak p$，$B'$ 向 $(A/\mathfrak p)[T]$ 映射的核为素，这些核的有限交是 $B'$ 的幂零根（各系数都在 $A$ 的幂零根中）。因此每个极小素是这些核之一。对 $B'$ 模一个这样的核，即为有限型的整 $A/\mathfrak p$-代数，分式域相对超越次至多 $1$。习题 6(a) 的整环版给其维数至多 $\dim A+1$，从而对 $B'$ 及原链同样成立。

**b)** 若 $A$ 有低维分支，结论按题面不成立。取 $A=k[X]\times k$、$B=k[X]\times k[T]\subseteq A[T]$，前分量只取 $T$ 的常数。二环都维数 $1$，但每个 $B_i$（$i>0$）是 $0\times k$，含非零幂等元。

准确的分支结论是：若 $\dim B=\dim A=d<\infty$，任何 $B_i$（$i>0$）都必须包含在所有满足 $\dim(A/\mathfrak p)=d$ 的极小素 $\mathfrak p$ 中。若有 $b\in B_i\setminus\mathfrak p$，把 $B$ 映入 $(A/\mathfrak p)[T]$ 得到分次整域 $D$，含非零正次元。$D_+$ 是收缩为零的非零素。把一条从零起的长度 $d$ 的 $A/\mathfrak p$ 素链经 $D\twoheadrightarrow D/D_+=A/\mathfrak p$ 提升，再于下方加上 $(0)\subsetneq D_+$，给 $\dim D\ge d+1$，与 $\dim B=d$ 矛盾。特别是 $A$ 等维时，题给结论对每个 $i\ge1$ 都成立。

---
