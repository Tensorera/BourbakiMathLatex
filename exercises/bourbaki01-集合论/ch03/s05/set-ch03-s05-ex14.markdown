## 题面

设E为具有n个元素的有限集，令 $(a_{j})_{1 \leqslant j \leqslant n}$ 为按某种顺序排列的E的元素序列，并令 $(\mathbf{A}_{i})_{1 \leqslant i \leqslant m}$ 为E的子集序列。

(a) 对于每个指标 $j$ ，令 $k_{j}$ 为指标 $i$ （满足 $a_{j} \in \mathbf{A}_{i}$ ）的个数，并令 $\mathbf{S}_{i} = \operatorname{Card}(\mathbf{A}_{i})$ . 证明

$$
\sum_ {j = 1} ^ {n} k _ {j} = \sum_ {i = 1} ^ {m} s _ {i}.
$$

(b) 假设对于 E 中两个元素的每个子集 $\{x, y\}$ ，恰好存在一个索引 $i$ 使得 $x$ 和 $y$ 包含于 $\mathbf{A}_i$ . 证明：如果 $a_j \notin \mathbf{A}_i$ ，那么 $\mathbf{S}_i \leqslant k_j$ .

(c) 根据(b)的假设，证明 $m \geqslant n$ 。（令 $k_n$ 是这些数中最小的 $k_j$ 。证明我们可以假设，每当 $i \leqslant k_n$ , $j \leqslant k_n$ ，以及 $i \neq j$ ，我们有 $a_j \notin A_i$ 和 $a_n \notin A_j$ 对于所有 $j \geqslant k_n$ .)

(d) 根据(b)的假设，证明 $m = n$ 当且仅当以下两种备选情况之一成立时：(i) $A_1 = \{a_1, a_2, \ldots, a_{n-1}\}$ , $A_i = \{a_{i-1}, a_n\}$ 对于 $i = 2, \ldots, n$ ；(ii) $n = k(k - 1) + 1$ ，每个 $A_i$ 具有 $k$ 个元素，且 $E$ 的每个元素恰好属于 $k$ 个集合 $A_i$ .

## 解答

---
