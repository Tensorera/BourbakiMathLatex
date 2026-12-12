## 题面

**第 23 题**

**a)** 设 A 为满足 $e(A) = 1$ 的诺特局部环。证明 A 有唯一的极小素理想 $p$，使得 $\dim(A) = \dim(A/p)$。此外证明有 $\text{long}(A_p) = 1$ 及 $e(A/p) = 1$（§ 7, no. 1, 注记 4）。

**b)** 回忆（p. 82, 习题 10），若对于 A 的每个极小素理想 q 都有 $\dim(A/q) = \dim(A)$，则称局部环是等维的；若 A-模 A 没有嵌入相伴素理想，则称其没有嵌入素理想（IV, § 2, no. 3, 注记）。* 将在第 X 章看到，Macaulay 局部环的整商的完备化具有这两个性质。* 设 A 为无嵌入素理想的等维诺特局部环，且 $e(A) = 1$。证明 A 是整环。

## 解答

**a)** 令 $d=\dim A$。重数的结合公式给出
$$
1=e(A)=\sum_{\substack{\mathfrak q\in\operatorname{Min}(A)\\ \dim A/\mathfrak q=d}}
\ell_{A_{\mathfrak q}}(A_{\mathfrak q})\, e(A/\mathfrak q).
$$
每一项是正整数的乘积，因此指标恰有一个 $\mathfrak p$，且两个因子都等于 $1$。

**b)** 等维性说明 $\mathfrak p$ 是唯一的极小素理想。又没有嵌入素理想，故 $\operatorname{Ass}_A(A)=\{\mathfrak p\}$，从而 $A\to A_{\mathfrak p}$ 单射（相关素理想的局部化检测）。由 a)，$A_{\mathfrak p}$ 长度为 $1$，所以是域。因此其子环 $A$ 为整环。

---
