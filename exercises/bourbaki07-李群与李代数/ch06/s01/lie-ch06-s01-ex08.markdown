## 题面

**第 8 题**

下文考虑的所有根系都相对于实向量空间。我们用 $(x|y)$ 表示在 Weyl 群下不变的标量积（参见第 3 号）。

令 R 为约化根系，C 为一个室，$2\sigma$ 为 $R^{-}$ 的正元素之和，$P'(R)$ 为满足 $x \in P(R)$ 且 $\langle x, \sigma \rangle \in Z$ 的集合。于是，$Q(R) \subseteq P'(R) \subseteq P(R)$，且 $P(R)/P'(R)$ 的阶为 1 或 2。令 $(\beta_{1}, \ldots, \beta_{l})$ 为与 C 对应的 $R^{-}$ 的基，并置 $2\sigma = n_{1}\beta_{1} + \cdots + n_{l}\beta_{l}$，其中 $n_{i}$ 是 >0 的整数。则 $P(R) = P'(R)$ 当且仅当所有 $n_{i}$ 都是偶数。

## 解答

\(2\sigma\) 是正余根总和。简单反射 \(s_i\) 置换除 \(\beta_i\) 外的正余根，并把 \(\beta_i\) 变号，故 \(s_i\sigma=\sigma-\beta_i\)，比较反射公式得 \(\langle\alpha_i,\sigma\rangle=1\)。所以 \(Q(R)\subseteq P'(R)\)。因 \(2\sigma\in Q(R^\vee)\)，对任意 \(x\in P(R)\)，\(2\langle x,\sigma\rangle\in\mathbb Z\)，故 \(P'(R)\) 是映射 \(P(R)\to\tfrac12\mathbb Z/\mathbb Z\) 的核，指数为 \(1\) 或 \(2\)。

以 \(\omega_i\) 为对偶于 \(\beta_i\) 的基本权，则 \(\langle\omega_i,\sigma\rangle=n_i/2\)。这些基本权生成 \(P(R)\)，所以该映射为零恰当每个 \(n_i\) 均偶。

---
