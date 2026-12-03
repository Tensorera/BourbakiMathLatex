## 题面

**第 7 题** ¶

设 R 为环。若有序对 (A, p) 由 R 的子环 A 及 A 的素理想 p 组成，且不存在由 R 的子环 A' 及 A' 的素理想 p' 组成的有序对满足 A ⊂ A'、A' ≠ A 且 p' ∩ A = p，则称 (A, p) 在 R 中是极大的。

**(a)** 对于 R 的每个子环 B 及 B 的每个素理想 q，存在在 R 中极大的有序对 $(A, p)$，使 $A \supset B$ 且 $q = p \cap B$。

**(b)** 有序对 (A, p) 在 R 中极大的充要条件是：对于所有 $s \in R - A$，存在元素 $c_{i} \in p$ 的有限族（$1 \leqslant i \leqslant n$），使元素 $b = c_{1}s + c_{2}s^{2} + \cdots + c_{n}s^{n}$ 属于 A - p（使用《代数》第二章 § 2 第 5 节命题 11 的推论 3）。

**(c)** 证明若有序对 $(\mathbf{A},\mathfrak{p})$ 在 $\mathbf{R}$ 中极大，则 $\mathbf{R} - \mathbf{A}$ 中两个元素之积属于 $\mathbf{R} - \mathbf{A}$。（若 $s,s'$ 属于 $\mathbf{R} - \mathbf{A}$ 且 $ss' = a\in \mathbf{A}$，考虑满足下述条件的最小整数 $n,m$：存在 $c_{i}\in \mathfrak{p}$（$1\leqslant i\leqslant n$）使 $b = \sum_{i}c_{i}s^{i}\in \mathbf{A} - \mathfrak{p}$，以及 $c_{j}'\in \mathfrak{p}$（$1\leqslant j\leqslant m$）使

$$
b ^ {\prime} = \sum_ {j} c _ {j} ^ {\prime} s ^ {\prime j} \in A - p;
$$

例如设 $n \geqslant m$，考察 $bb' \in A - p$，由整数 $n$ 的定义得到矛盾。）

**(d)** 在 (c) 的假设下，令 $S = R - A$；证明理想 $p_1$ 是 $A$ 中由 $a \in A$ 构成的集合，其中存在 $s \in S$ 使 $sa \in A$，并且它包含于 $p$（使用 (b)）。同理，理想 $p_0$ 是 $A$ 中由 $a \in A$ 构成的集合，其中 $sa \in A$ 对所有 $s \in S$ 成立，并且它包含于 $p$（习题 6 (b)）。记 $A' = A / p_0$、$p' = p / p_0$ 和 $R' = R / p_0$；有序对 $(A', p')$ 于是是整环 $\mathbf{R}'$ 中的极大有序对，并且对于每个非零 $a' \in \mathbf{A}'$，存在 $s' \in \mathbf{S}' = \mathbf{R}' - \mathbf{A}'$，使 $s'a' \in \mathbf{S}'$。

**(e)** 设 $(\mathbf{A},\mathfrak{p})$ 为整域 $\mathbf{R}$ 中的极大有序对，使得对于每个非零 $a\in \mathbf{A}$，存在 $s\in S = R - A$ 使 $sa\in S$。记 $\mathrm{S}_0 = \mathrm{S}\cup \{1\}$，并令 $\mathbb{R}_0$ 表示分式环 $\mathrm{S}_0^{-1}\mathrm{R}$；典范同态 $\mathbb{R}\to \mathbb{R}_0$ 是单射，因而将 $\mathbb{R}$ 识别为 $\mathbb{R}_0$ 的子环。证明 $\mathbb{R}_0$ 是域，并可识别为 $\mathbb{R}$ 的分式域。令 $(\mathbf{B},\mathfrak{q})$ 为 $\mathbb{R}_0$ 中的极大有序对，使 $\mathbf{B}\supset \mathbf{A}$ 且 $\mathfrak{q}\cap \mathbf{A} = \mathfrak{p}$。证明 $\mathbf{B}\cap \mathbf{R} = \mathbf{A}$；换言之，$\mathbf{A}$ 是 $\mathbf{R}$ 与 $\mathbb{R}_0$ 中某个赋值环的交，且 $\mathfrak{p}$ 是 $\mathbf{A}$ 与该赋值环的极大理想的交。

**(f)**

## 解答

---
