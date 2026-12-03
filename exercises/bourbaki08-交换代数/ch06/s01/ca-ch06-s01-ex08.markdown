## 题面

**第 8 题** ¶

给定环 A，若系数属于 A 的多项式 P(X $_{1}$ , …, X $_{n}$ ) 具有形式 X $^{\alpha}$ + ∑ $_{\beta} c_{\beta}$ X $^{\beta}$，则称其为主导的，其中 β < α 属于乘积有序集 N $^{n}$，并且对所有满足 c $_{\beta}$ ≠ 0 的 β 都如此。在环 R 中，若子环 A 对每个主导多项式 P ∈ A[X $_{1}$ , …, X $_{n}$ ]（任意 n）都满足：P(s $_{1}$ , …, s $_{n}$ ) ≠ 0 对所有元素 s $_{i}$ ∈ R − A（1 ≤ i ≤ n），则称 A 为旁赋值的。

**(a)** 证明若 $\mathbf{A}$ 在 $\mathbb{R}$ 中是旁赋值的，则 $\mathbf{S} = \mathbf{R} - \mathbf{A}$ 中两个元素之积属于 $\mathbf{S}$。

**(b)** 设 A 是环 R 的子环，且 S = R - A 中两个元素之积属于 S；令 $p_{0}$ 为 R 和 A 中由 $a \in A$ 组成的素理想，其中 $sa \in A$ 对所有 $s \in S$ 成立（习题 6 (b)）。A 在 R 中为旁赋值的充要条件是 $A/p_{0}$ 在 $R/p_{0}$ 中为旁赋值的。

**(c)** 设 R 是环，$h: \mathbf{R} \to \mathbf{R}'$ 是环同态。若 $\mathbf{A}'$ 是 $\mathbf{R}'$ 的旁赋值子环，$\mathbf{A} = \bar{h}^{-1}(\mathbf{A}')$ 在 R 中旁赋值。由此证明：若 $(\mathbf{A}, p)$ 是 R 中的极大有序对（习题 7），则 A 在 R 中旁赋值（使用 (b) 及习题 7 (d)、(e)）。

**(d)** 设 $\mathbf{R}'$ 为环，$\mathbf{R}$ 为 $\mathbf{R}'$ 的子环。若 $\mathbf{A}$ 是 $\mathbf{R}$ 的旁赋值子环，证明存在旁赋值子环 $\mathbf{A}'$，它属于 $\mathbf{R}'$，使 $\mathbf{A}' \cap \mathbf{R} = \mathbf{A}$。（若 $S = R - A$ 且 $S_0 = S \cup \{1\}$，考察环 $T' = S_0^{-1}R'$ 及典范同态 $h: R' \to T'$。令 $\mathbf{B}$ 为 $T'$ 中由 $h(A) \cup (h(S))^{-1}$ 生成的子环，令 $\mathfrak{b}$ 为 $\mathbf{B}$ 中由 $(h(S))^{-1}$ 生成的理想。证明 $\mathfrak{b} \neq \mathbf{B}$；取极大有序对 $(\mathbf{A}^{\prime \prime}, \mathfrak{p}^{\prime \prime})$，它属于 $\mathbf{T}'$，使 $\mathbf{B} \subset \mathbf{A}''$ 且 $\mathfrak{b} \subset \mathfrak{p}''$，并令 $\mathbf{A}' = \overline{h}^{-1}(\mathbf{A}'')$。

由此证明，若 R 是整环，则 R 的旁赋值子环正好是 R 与其分式域的赋值环的交。

## 解答

---
