## 题面

**第 9 题** ¶

沿用前一习题的记号。在 $M$ 上置字典序。令 $l \in \mathbf{N}$。称 $A$ 为 $\mathcal{M}_{l}$ 的初始子集，若对每个 $m \in \mathrm{A}$，集合

$$
[ m ] = \{m ^ {\prime} \in \mathcal {M} _ {d (m)} | m ^ {\prime} <   m \}
$$

包含于 A。

**a)** 令 $l \in \mathbf{N}$（分别令 $l \in \mathbf{N} - \{0\}$）且令 $\mathbf{A} \subset \mathcal{M}_l$ 为初始段。证明 $\delta \mathbf{A}$（分别为 $d\mathbf{A}$）是 $\mathcal{M}_{l+1}$（分别为 $\mathcal{M}_{l-1}$）的初始段。假设 $\mathbf{A}$ 有最大元素 $m = X_1^{a_1} \ldots X_n^{a_n}$。确定 $\delta \mathbf{A}$（分别 $d\mathbf{A}$）的最大元素。

**b)** 令 $l \in \mathbf{N} - \{0\}$，并令 $\mathbf{A} \subset \mathcal{M}_l$ 为非空有限初始段。令 $\mathrm{X}_{a_l}$ 为满足 $[\mathrm{X}_{a_l}^l] \subset \mathbf{A}$ 的最大变量。证明每个 $m$（属于 $\mathbf{A} - [\mathrm{X}_{a_l}^l]$）都等于 1 或被 $\mathrm{X}_{a_l + 1}$ 整除，并且 $\mathrm{A}' = \{m \in \mathcal{M}_{l-1}|m\mathrm{X}_{a_l + 1} \in \mathbf{A} - [\mathrm{X}_{a_l}^l]\}$ 是 $\mathcal{M}_{l-1}$ 的初始段。由前述结果推出 $\operatorname{Card}([X_1^{b_1} ... X_n^{b_n}])$ 的一个表达式。

**c)** 由前述结果推出，对于每个 $l \in \mathbf{N} - \{0\}$ 和 $\mathcal{M}_l$ 的每个有限初始段 A，都有 $\text{Card}(\delta\text{A}) = \partial_l(\text{Card}(\text{A}))$，其中 $\partial_l$ 在习题 7 中定义。类似地计算 $\text{Card}(d\text{A})$。

**d)** 对于每个 $l \in \mathbf{N}$ 和每个 $n \in \mathbf{N}$，置

$$
\mu (n) = \inf_{\substack{\mathbf{A}\subset \mathcal{M}_{l}\\ \operatorname{Card}(\mathbf{A}) = n}}\operatorname{Card}(d\mathbf{A}),
$$

并记 $m_{n}$ 为第 $n$ 个单项式（按 $\mathcal{M}_{l}$ 的字典序排列）（置 $m_{0}=1$）。

对于 $\mathcal{M}_{l}$ 的每个有限子集 A，记 CA 为 $\mathcal{M}_{l}$ 的初始段，使得 $\mathrm{Card(A)} = \mathrm{Card(CA)}$。证明以下三个断言等价：

(MC1) 对于每个 $l \in \mathbf{N}$ 和每个子集 $\mathbf{A} \subset \mathcal{M}_l$，都有 $\mathbf{C}\delta \mathbf{A} \subset \delta \mathbf{CA}$；

(MC2) 对于每个 $l \in \mathbf{N}$ 和每个子集 $\mathbf{A} \subset \mathcal{M}_l$，都有 $d\mathbf{CA} \subset \mathbf{CdA}$；

(MC3) 对于每个 $l \in \mathbf{N}$ 和每个 $n \in \mathbf{N}$，都有 $\operatorname{Card}(d[m_n]) = \mu(n)$。

## 解答

---
