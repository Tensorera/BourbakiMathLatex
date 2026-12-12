## 题面

**第 14 题** ¶

设 A 为 Prüfer 整环（§ 2 习题 12），M、N 为 A 的分式域上有限秩 n 向量空间 V 中的两个有限生成格。对 A 中每个 $c \neq 0$（设它满足 $cN \subset M$），考虑行列式理想 $\mathfrak{d}_{k}(M/cN)$（习题 10）并记：

$$
\mathfrak {d} _ {k} (\mathbf {N}, \mathbf {M}) = c ^ {k - n} \mathfrak {d} _ {k} (\mathbf {M} / c \mathbf {N}).
$$

**(a)** 证明 $\mathfrak{d}_k(\mathbf{N},\mathbf{M})$ 不依赖于 $c$ 的选取，只要 $c\mathbf{N}\subset \mathbf{M}$；它们称为 $\mathbf{N}$ 关于 $\mathbf{M}$ 的行列式理想。

**(b)** $\mathfrak{d}_k(\mathbf{N},\mathbf{M})\subset \mathfrak{d}_{k + 1}(\mathbf{N},\mathbf{M})$ 且 $\mathfrak{d}_n(\mathbf{N},\mathbf{M}) = \mathbf{A}$。证明：若记 $\mathfrak{e}_k(\mathbf{N},\mathbf{M}) = \mathfrak{d}_{n - k}(\mathbf{N},\mathbf{M})(\mathfrak{d}_{n - k + 1}(\mathbf{N},\mathbf{M}))^{-1}$，则整理想 $\mathfrak{e}_k(\mathbf{N},\mathbf{M})$ 满足 $\mathfrak{e}_k(\mathbf{N},\mathbf{M})\supset \mathfrak{e}_{k + 1}(\mathbf{N},\mathbf{M})$（对 $1\leqslant k\leqslant n$）；有限生成理想 $\mathfrak{e}_k(\mathbf{N},\mathbf{M})$ 称为 $\mathbf{N}$ 关于 $\mathbf{M}$ 的不变因子（考虑 $\mathrm{A_m}$ -模 $\mathrm{M_m}$ 与 $\mathrm{N_m}$，其中 $\mathfrak{m}$ 取遍 $\mathrm{A}$ 的每个极大理想）。

**(c)** 若 M 是 V 的格而 N 是 V 的秩为 q < n 的子空间 W 中的格，则 N 关于 M ∩ W 的不变因子称为 N 关于 M 的不变因子。说明《代数》第 VII 章 § 4 习题 8 至 10 与 14 至 16 可以怎样推广。

## 解答

**(a)** $M,N$ 都是有限生成无挠模，因而在每个极大理想的赋值环 $R=A_{\mathfrak m}$ 上自由。有限矩阵在赋值环上也可作 Smith 对角化：从非零条目中取一个整除全体的条目作为主元，以行列运算消去该行和列，再递归。对分式矩阵先清分母。因此局部可以写 $M_R=\sum R u_i$、$N_R=\sum R t_i u_i$，其中 $t_i\in K^\times$、$t_i\mid t_{i+1}$（商属于 $R$）。则
$$
\mathfrak d_k(M/cN)R=(c^{n-k}t_1\cdots t_{n-k})R\qquad(0\le k\le n).
$$
所以 $\mathfrak d_k(N,M)R=(t_1\cdots t_{n-k})R$。在所有极大理想处的局部化决定分式理想，故独立于 $c$。指标应限于 $0\le k\le n$，否则归一化对 $c$ 的依赖仍在。

**(b)** 每个这里出现的行列式理想非零且有限生成：$M,cN$ 都有限生成投射，故商有限呈示，可以用有限关系矩阵计算。这些非零分式理想在 Prüfer 环上可逆。上式给出 $\mathfrak d_n=A$ 和 $\mathfrak e_k R=t_k R$，因此 $\mathfrak e_k\supseteq\mathfrak e_{k+1}$ 对 $k<n$ 成立。若 $N\subseteq M$，每个 $t_i$ 属于 $R$，所以 $\mathfrak e_k$ 是整理想且 $\mathfrak d_k\subseteq\mathfrak d_{k+1}$。一般分式格没有这两条结论，例如 $N=\tfrac12\mathbf Z,M=\mathbf Z$ 时 $\mathfrak e_1=\tfrac12\mathbf Z$ 并不包含于 $A=\mathfrak d_1$。

**(c)** $M\cap W$ 是有限生成的：$M/(M\cap W)$ 是 $V/W$ 中的有限生成无挠模，故投射，所以 $M\cap W$ 是 $M$ 的直和因子。沿用习题 11(d) 的六条公式，在每个 $A_{\mathfrak m}$ 上把离散赋值指数换成赋值环的主分式理想。那些证明只用了有限矩阵对角化、理想比较，以及有限呈示模的循环分解和对偶，故适用于任意值群。其中使用了子模生成数的陈述要求这些局部子模有限生成，使用循环分解的挠模取有限呈示。局部等式和包含在所有极大理想处成立即为全局的理想等式和包含；依这种方式，习题 9 的极小公式与乘积整除、习题 10 和 14 的移位整除均可直接表述成分式理想关系。用元素的最大公因子表示时，改用相关分式理想之和。局部存在性结论给出局部子模或商模；对 Dedekind 环上有限生成挠模，可如习题 11(d) 用有限个主分量合并。一般结论无须假设局部选出的循环分解已经在整个 Prüfer 环上拼接。

---
