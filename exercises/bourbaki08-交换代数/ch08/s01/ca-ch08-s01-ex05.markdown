## 题面

**第 5 题**

若 A 是环（不必交换），M 是左 A-模，则以 Kdev(M) 表示按包含关系排序的 M 的子模集合的偏差。规定 $Kdev(A) = Kdev(A_s)$。

**a)** 若 N 是 A-模 M 的子模，则有

$$
\operatorname{Kdev} (\mathbf {M}) = \sup (\operatorname{Kdev} (\mathbf {N}), \operatorname{Kdev} (\mathbf {M} / \mathbf {N}))  .
$$

**b)** 假设 A 交换。若 p 和 q 是 A 的两个素理想，满足 p ⊂ q 且 p ≠ q，则有 dev(A/p) > dev(A/q)。（使用理想 p + Ax，其中 x 是 q - p 中的元素。）推导出 dim(A) ≤ Kdev(A)。

**c)** 假设 A 是交换诺特环。证明 dim(A) = Kdev(A)（对 dim(A) 作归纳，假设对于每个交换诺特环 B，只要 dim(B) < dim(A) 就有 Kdev(B) ≤ dim(B)；令 S 为 A 中不属于任何满足 dim(A) = dim(A/p) 的 A 的素理想 p 的元素 s 所成的集合；证明：对于每个有限生成 A-模 M，若 $S^{-1}M = 0$，则有 $\mathrm{Kdev}(\bar{\mathrm{M}}) < \dim(\mathrm{A})$；利用 $S^{-1}A$ 为 Artin 环这一事实，从而推出 $\mathrm{Kdev}(\mathrm{A}) \leqslant \dim(\mathrm{A})$。证明对每个有限生成 A-模 M 都有 $\dim(\mathrm{M}) = \mathrm{Kdev}(\mathrm{M})$。

## 解答

---
