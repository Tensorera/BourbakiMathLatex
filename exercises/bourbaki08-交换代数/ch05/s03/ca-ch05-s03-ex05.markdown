## 题面

**第 5 题** ¶

设 A 是整环，B ⊃ A 是 A 的分式域 K 的子环；设 A 在 B 中整闭，且 B 包含元素 t，使 B 是有限生成 A[t]-模。

**(a)** 设 F 是一个 $\neq 0$ 的多项式，属于 A[X]，使 $F(t)$ 属于导子 $\mathfrak{f}$（B 相对于 A[t] 的）；证明：若 $c$ 是 F 的首项系数，则 $c$ 属于 $\mathfrak{f}$ 的根。（通过考虑环 A[ $c^{-1}$ ] 与 B[ $c^{-1}$ ]，化归为证明：当 $c = 1$ 时必有 B = A[t]。另一方面，可设 F(t) $\neq 0$，否则 $t \in \mathbf{A}$。对每个 $x \in \mathbf{B}$，由假设

$$
x \mathrm{F} (t) = \mathrm{F} (t) \mathrm{Q} (t) + \mathrm{R} (t)
$$

其中 Q 与 R 是 A[X] 中的多项式，且 $\deg(\mathrm{R}) < \deg(\mathrm{F})$；只需考虑 $\mathrm{R}(t) \neq 0$ 的情形；若 $y = \mathrm{R}(t)(\mathrm{F}(t))^{-1} = x - \mathrm{Q}(t)$，证明 t 在 $A[y^{-1}]$ 上整，并由此推出 y 在 A 上整。）

**(b)** 再设 A 是 Noether 的；设 q 是属于 $\operatorname{Ass}(B/\mathfrak{f})$ 的 B 的素理想。证明：若 $\omega$ 是从 B 到 $B/q$ 的分式域的典范同态，则 $\omega(t)$ 在 $\mathbf{A}/(\mathfrak{q} \cap \mathbf{A})$ 的分式域上是超越的。（若 $p = q \cap A[t]$，则存在元素 $y \in B$，使 q 是由那些 $z \in B$（满足 $zy \in \mathfrak{f}$）组成之集；证明 p 是 $B' = A[t] + By$ 相对于 A[t] 的导子。然后利用 (a) 以反证法论证。）

**(c)** 设 A 是 Noether 的。设 n 是 B 的一个极大理想，$p = A \cap n$。证明：若 $A_{p} \neq B_{n}$，则存在 B 的素理想，它含于 n、异于 n 且包含 p。（设 $\mathfrak{f}$ 是 B 相对于 A[t] 的导子。先设 $n \supset \mathfrak{f}$；在 B 的含于 n 且包含 $\mathfrak{f}$ 的素理想所成之集中考虑一个极小元 q；考虑 A 在 B/q 中的典范像，并利用 (b) 与习题 4。若 $n \not\supset \mathfrak{f}$，则局部环 B\_n 等于局部环 A[t]\_\{n\_1\}，其中 n\_1 = n ∩ A[t]（§ 1 习题 16）。若 t ∈ A\_p，证明 A\_p = B\_n。反之，若 A\_p ≠ B\_n，则由 § 2 习题 14 (c) 推出 pA\_p[t] 是 A\_p[t] 的一个非极大素理想，并断定 pB\_n 是 B\_n 的异于 nB\_n 的素理想。）

## 解答

---
