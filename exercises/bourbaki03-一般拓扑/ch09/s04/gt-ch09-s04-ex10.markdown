## 题面

¶ 设 L 是一个不可数集，X 表示完全正则空间 $\mathbf{N}^{\mathrm{L}}$ （N 赋以离散拓扑）。设 A（相应地 B）是 X 中所有满足如下条件的 $x = (x(\lambda))_{\lambda \in \mathrm{L}}$ 组成的集合：对每个整数 $k \neq 0$ （相应地 $k \neq 1$ ），由 $\lambda \in \mathbf{L}$ 中满足 $x(\lambda) = k$ 者组成的集至多有一个元素。a) 证明 A 与 B 是 X 的两个不相交的闭子集。

b) 设 U、V 是 X 的两个开子集，满足 $A \subset U$ 与 $B \subset V$ 。令 $\Phi$ 表示 X 的所有初等集（第 I 章，§ 4，第 1 号）中其异于 N 的投影均由单独一个元素组成者所成的集合；对每个 $W \in \Phi$ ，令 $\mathrm{H}(\mathrm{W})$ 为所有满足下列条件的 $\lambda \in L$ 组成的集合：$\mathrm{pr}_{\lambda}(\mathrm{W})$ 由单独一个元素组成。证明存在 A 的点组成的一个序列 $(x_{n})$ 、一个集序列 $(\mathbf{U}_{n})$ （集取自 $\Phi$ ）、L 的不同元素组成的一个序列 $(\lambda_{n})$ 以及整数的一个严格递增序列 $(m(n))_{n \in \mathbb{N}}$ ，它们具有下列性质：(i) $U_{n} \subset U$ 是 $x_{n}$ 的一个邻域；(ii) $\mathrm{H}(\mathrm{U}_{n})$ 是诸 $\lambda_{k}$ （$k \leqslant m(n)$ ）组成的集合；(iii) $x_{0}(\lambda) = 0$ 对每个 $\lambda \in L$ 成立，且对每个 n > 0，$x_{n}(\lambda_{k}) = k$ （若 $k \leqslant m(n - 1)$ ），而 $x_{n}(\lambda) = 0$ 对所有其他 $\lambda \in L$ 成立。

c) 设 $y \in \mathbf{B}$ 是这样的点：$y(\lambda_k) = k$ 对每个整数 $k$ 成立，且 $y(\lambda) = \mathbf{1}$ 对所有 $\lambda \in \mathbf{L}$ 中异于诸 $\lambda_k$ 者成立。设 $\mathbf{V}_0 \subset \mathbf{V}$ 是 $\Phi$ 的一个包含 $y$ 的集合，并设 $n$ 是使 $\lambda_k \in \mathbf{L} - \mathbf{H}(\mathbf{V}_0)$ （对所有 $k > m(n)$ ）的整数。证明 $\mathbf{U}_{n+1} \cap \mathbf{V}_0 \neq \emptyset$ ，并推出 $\mathbf{X}$ 不是正规的。

## 解答

**a)** 若 $x\notin A$，在两个坐标上固定同一个非零重复值就给出避开 $A$ 的基本开邻域，所以 $A$ 闭；$B$ 同理。若 $x$ 同时属于两者，则每个自然数值在 $x$ 中至多出现一次，这将 $L$ 单射到 $\mathbb N$，与不可数矛盾。

**b)** 以正整数标记各 $\lambda_k$。取 $x_0$ 为全零点，选含它而含于 $U$ 的基本柱集 $U_0$。可再固定坐标，保证其有限支集非空，并将之枚举为 $\lambda_1,\ldots,\lambda_{m(0)}$。已定义到第 $n$ 步时，令 $x_{n+1}(\lambda_k)=k$ 对 $k\le m(n)$ 成立，其余处取零。非零值各只取一次，故 $x_{n+1}\in A$。取含它且在 $U$ 内的基本柱集，进一步约束此前所有坐标，另添至少一个新坐标。得到 $U_{n+1}$，将新约束坐标接在原枚举后，并令末指标为 $m(n+1)>m(n)$。所有要求由归纳成立。

**c)** 点 $y$ 如题，除数值 $1$ 之外每一值至多出现一次，故 $y\in B$。$V_0$ 的支集有限，故可选 $n$ 使它不含任何编号 $>m(n)$ 的 $\lambda_k$。凡两个基本柱集共同约束的坐标 $\lambda_k$ 都有 $k\le m(n)$，而两者在这些坐标都固定值 $k$。因此这些约束相容，$U_{n+1}\cap V_0\ne\varnothing$。于是 $U,V$ 不可能为不交邻域，$X$ 不正规。

---
