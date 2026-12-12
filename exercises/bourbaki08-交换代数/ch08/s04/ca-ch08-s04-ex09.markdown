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

以下用 $[m]$ 表示含端点 $m$ 的初始段，理由是 d) 的 $[m_n]$ 必须恰有 $n$ 项。若采用题面严格小于的约定，应把这些 $[m]$ 换成 $[m]\cup\{m\}$，而严格秩比以下公式少一。将度数 $\ell$ 的单项式写成有序因子列 $(j_1,\ldots,j_\ell)$，$j_1\le\cdots\le j_\ell$，从右往左比较。

**a)** 删除最小指标的因子给最大的一个下影，且此操作对同度单项式保序。因此 $\delta A$ 的条件就是删此一因子所得在 $A$，自然是初始段。如果 $\ell>0$ 且最大因子列为 $(j_1,\ldots,j_\ell)$，$\delta A$ 最大因子列是 $(j_1,j_1,j_2,\ldots,j_\ell)$：其尾等于给定最大列，头必须不超过 $j_1$。$dA$ 的最大元则是从 $m$ 删除最小指标因子所成的 $(j_2,\ldots,j_\ell)$；更小的任意列前添 $1$ 就回到 $A$，故它们全在下影。$\ell=0$ 时若 $A=\{1\}$，$\delta A$ 是全部一次元，无最大元；若 $A$ 为空，正次数的结果为空。空 $A$ 的下影也为空。

**b)** $A\setminus[X_{a_\ell}^\ell]$ 的每项的最大指标为 $a_\ell+1$：若更大，就会迫使 $X_{a_\ell+1}^\ell$ 已在 $A$。除去一个 $X_{a_\ell+1}$ 后，由乘该变量保序得到下一次的初始段。更明确地，对因子列 $j_1\le\cdots\le j_\ell$，从最末指标开始数，严格在它之前的单项式数为
$$
\sum_{i=1}^\ell\binom{j_i+i-2}{i}.
$$
可将因子列换成组合 $(j_i+i-1)_{i=1}^\ell$；按最后一个较小的位置分组，前 $i$ 个位置可从 $j_i+i-2$ 个整数中任取 $i$ 个，给所写和。含端点的 $[m]$ 的基数在此式加一。也可逐次用开头的剥离递推计数。

**c)** 令 $n=|A|$，将习题 7 的 $n$ 写成 $\ell$ 位数字 $a_{\ell,i}$。由 b)，第一个遗漏单项式的因子列为 $(a_{\ell,i}+1)_{i=1}^\ell$。由 a)，$\delta A$ 的第一个遗漏是此列之前添一个 $1$，因为它删最小因子后为第一遗漏，且是可有这个尾的最小列。按习题 7(a) 的升阶数字，这恰说明 $|\delta A|=\partial_\ell(n)$。对于 $\ell\ge2$，$dA$ 为初始段，且对每个基数为 $v$ 的初始段 $B$，$dA\subset B$ 当且仅当 $A\subset\delta B$，即 $n\le\partial_{\ell-1}(v)$，故 $|dA|=\partial_\ell^*(n)$。$\ell=1$ 时非空 $A$ 的下影只有 $1$，空集下影为空。

**d)** 对有限子集，压缩 $C$ 按基数排序，保包含。若 MC2 成立，对 $\delta A$ 应用它，得到 $dC\delta A\subset Cd\delta A\subset CA$；用习题 8 的伴随即 MC1。若 MC1 成立，对 $dA$ 应用它，得 $CA\subset C\delta dA\subset\delta CdA$，再伴随即 MC2。MC2 等价于每个初始段在等基数的集合中使下影基数最小，因为初始段的下影仍初始，比较包含就是比较基数。因此等价于 MC3。$n=0$ 时按空段处理；$\ell=0$ 的直接结论由仅有单项式 $1$ 得到。无限初始段压缩若也取全本层，正次数层的无限情形可由相应的有限子集逐个扩大，结论一致。

---
