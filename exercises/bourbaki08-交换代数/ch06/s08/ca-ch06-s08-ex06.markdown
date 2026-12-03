## 题面

**第 6 题** ¶

设 K 为域，v 为 K 上的赋值，A 为 v 的环。

**(a)** 假设 A 是 Hensel 的（第三章 § 4，习题 3）；此时我们也约定称 K 关于 v 是 Hensel 的。于是对 K 的每个代数扩张 L 以及 L 上延拓 v 的每个赋值 ，$v'$ 的环  都是 Hensel 的（第三章 § 4，习题 4）。$A'$$v'$ 都是 Hensel 的（第三章 § 4，习题 4）。

**(b)** 若 K 关于 v 完备且 v 的高度为 1，则 A 是 Hensel 的。给出 K 关于 v 完备、v 的高度为 2 而 A 不是 Hensel 环的例子（参见习题 1）。

**(c)** 若 K 关于 v 线性紧，证明 K 是 Hensel 的。（在第三章 § 4，习题 3 的条件 (H) 的记号中，令 L 表示 A 的素理想所成的集合（按包含关系）全序，令 $\mathcal{L}$ 表示有序对 (B, φ) 所成的集合，其中 B 是 L 的良序子集（关于关系 ⊃），而 φ: p ↦ (Q\_p, Q'\_p) 是从 B 到集合 A[X] × A[X] 的映射，满足以下性质：(1) Q\_p 与 Q'\_p 分别为次数 deg( $\overline{Q}$ ) 与 deg( $\overline{Q}'$ ) 的首一多项式；(2) 若 p ⊃ q 是 B 的两个元素，则多项式 Q\_p - Q\_q 与 Q'\_p - Q'\_q 的系数属于 p；(3) 多项式 P - Q\_pQ'\_p 的系数属于 p；(4) $\bar{f}(Q_{p}) = \overline{Q}, \bar{f}(Q'_{p}) = \overline{Q}'$。在 L 上规定序：当 B ⊂ B' 且 φ' 是 φ 到 B' 的延拓时，置 (B, φ) ≤ (B', φ')。证明 L 有极大元 (B₀, φ₀)，且 B₀ 有一个等于 (0) 的末元：反设之，并根据 B₀ 是否有末元分两种情形。前一种情形中，若 p 是该末元，取 c ∈ A，使得 v(c) 是 v 在多项式 P - Q\_pQ'\_p 的系数集上所取的最小值，并令 p' 为包含 c 的 A 的最小素理想；若 p' = p，则使用 § 4 的习题 2 (a) 以及线性紧模被闭子模取商后仍线性紧、因而完备这一事实。反之，若 B₀ 没有末元，则直接使用 A 线性紧的假设。）

**(d)** 用习题 5 的记号，证明 A 为 Hensel 环的充要条件是  与 $\mathbf{A}'$ 都是 Hensel 环。（注意，若 $\mathbf{A}''$，则存在 $\mathbf{P} \in \mathbf{A}'[\mathbf{X}]$，使得 $a \in \mathbf{A}$（其中 n 是 $a^n\mathbf{P}(\mathbf{X}/a) \in \mathbf{A}[\mathbf{X}]$ 的次数）；为验证 $n$$\mathbf{P}$ 的第三章 § 4，习题 3 的公理 (H)，只需考虑 $\mathbf{A}'$ 中的多项式；使用 $\mathbf{A}[\mathbf{X}]$ 这一事实，其中 $\mathbf{A}' = \mathbf{A}_{\mathfrak{p}}$ 是包含于极大理想 $\mathfrak{p}$ 的  的素理想，并注意若 $\mathbf{A}$ 中的两个多项式强互素，则它们在 $\mathfrak{m}$$(\mathbf{A}/\mathfrak{p})[\mathbf{X}]$ 中的像也强互素。）$(\mathbf{A}/\mathfrak{m})[\mathbf{X}]$ 中的像也强互素。）

**(e)** 假设 A 是 Hensel 环；于是对 K 的每个代数扩张 L，在 L 上存在（除等价外）唯一一个延拓 v 的赋值。（若  是首一不可约多项式，$P \in A[X]$（$x_{i}$）是 P 在其分裂域 N 中的不同根，证明对 N 上每个延拓 v 的赋值 $1 \leqslant i \leqslant m$，当 $v'$ 时各  都相等。）反之，若赋值环 A 具有此性质，则 A 是 Hensel 环（注意在 A 在 L 中的整闭包 $v'(x_{i})$ 中，位于 m 之上的极大理想至多有一个（第五章 § 1，习题 13），从而若 $1 \leqslant i \leqslant m$$A'$ 是首一不可约多项式，则其在 $P \in A[X]$ 中的像不可能是两个互素多项式的乘积）。$(\mathbf{A}/\mathfrak{m})[\mathbf{X}]$ 中的像不可能是两个互素多项式的乘积）。

## 解答

---
