## 题面

**第 11 题** ¶

(a) 设 A 是局部整闭整环，m 是它的极大理想，K 是它的分式域，K' 是 K 的有限 Galois 扩张，A' 是 A 在 K' 中的整闭包，m' 是 A' 的位于 m 之上的一个极大理想，B = $\mathbf{A}^{\mathbb{Z}}(\mathfrak{m}')$ 是它的分解环，n = m' ∩ B。对每个整数 k > 0，有 B = A + n\^{}k（按命题 4 的方式进行论证）。此外，存在 $\mathbf{K}^{\mathbf{Z}}$（B 的分式域）的一个本原元 z 使得 z ∈ n；由此推出 n ∩ A[z] = mA[z]。

**(b)** 证明：对每个整数 $k$，有 $\mathfrak{m}^k\mathrm{B}_{\mathfrak{n}} \cap \mathrm{A} = \mathfrak{m}^k$。（若 $x \in \mathfrak{m}^k\mathrm{B}_{\mathfrak{n}} \cap \mathrm{A}$，注意存在 $t \in \mathrm{A}[z]$（其中 $z$ 如 (a) 中所定义），使得 $t \notin \mathfrak{n}$ 且 $tx \in \mathfrak{m}^k\mathrm{A}[z]$；记 $t = t_0 + t_1z + \dots + t_{r-1}z^{r-1}$（其中 $r$ 是次数 $[\mathbf{K}^{\mathbf{Z}}: \mathbf{K}]$），由此推出 $t_0x \in \mathfrak{m}^k$ 且 $t_0 \notin \mathfrak{m}$。）

**(c)** 现在设 $\mathbf{K}'$ 是 $\mathbf{K}$ 的任意 Galois 扩张。保持与上面相同的记号，证明仍有 $\mathbf{B} = \mathbf{A} + \mathfrak{n}^k$ 与 $\mathfrak{m}^k\mathrm{B}_{\mathfrak{n}} \cap \mathbf{A} = \mathfrak{m}^k$（注意 $\mathbf{A}^{\mathbb{Z}}(\mathfrak{m}')$ 的每个元素都包含在 $\mathfrak{m}' \cap \mathbf{C}$ 的分解环中，其中 $\mathbf{C}$ 是 $\mathbf{A}$ 在 $\mathbf{K}'$ 的一个有限 Galois 子扩张中的整闭包）。

**(d)** 在 (c) 的假设下，证明：若 A 是 Noether 的，则 $B_{n}$ 亦然。（注意 $B_{n}$ 关于 m-进拓扑的 Hausdorff 完备化依 (c) 可等同于 A 的完备化 $\hat{A}$；若 $\phi: B_{n} \rightarrow \hat{A}$ 是

典范同态，证明：对每个理想 $a$（$B_n$ 中的任意理想），有 $\phi(a\hat{A}) = a$，为此利用 $\hat{A}$ 中每个理想都是有限生成的这一事实，从而 $a\hat{A}$ 由 $a$ 的有限多个元素生成，于是化归为 $K'$ 是 $K$ 的有限扩张的情形。）

## 解答

**(a)** 令 $D$ 为 $\mathfrak m'$ 的分解群，$B=(A')^D$，$F=(K')^D$ 为其分式域。$B$ 中位于 $\mathfrak m$ 上的极大理想有限，因为它们都是 $A'$ 中那有限个 Galois 共轭理想的收缩；$\mathfrak m'$ 是 $A'$ 中唯一位于 $\mathfrak n$ 上的素理想（命题 4 (i)）。在 $B$ 中用中国剩余定理选取 $z$，使 $z\equiv0\bmod\mathfrak n$，且在其余这些极大理想模下等于 $1$。若 $\sigma\notin D$，则 $\sigma^{-1}\mathfrak m'$ 在 $B$ 中的收缩不是 $\mathfrak n$，故 $\sigma(z)\equiv1\bmod\mathfrak m'$。因此 $z$ 的稳定子正是 $D$，即 $K(z)=F$。它的极小多项式 $P\in A[T]$ 将各 Galois 共轭作为根，模 $\mathfrak m$ 恰为 $T(T-1)^{r-1}$（$r=[F:K]$），故 $P'(z)\notin\mathfrak n$。

写 $C=A[z]$。题列的收缩式应为
$$
\mathfrak q=\mathfrak n\cap C=\mathfrak m C+zC .
$$
这是由含 $z$ 的剩余同态直接得到的；若 $r>1$，则 $z$ 是 $C$ 的幂基中的一个元素，所以 $z\notin\mathfrak m C$。但在局部化后，确有 $\mathfrak q C_{\mathfrak q}=\mathfrak m C_{\mathfrak q}$：写 $P(T)=P(0)+TU(T)$，则 $P(0)\in\mathfrak m$、$U(z)\notin\mathfrak q$，所以 $z=-P(0)/U(z)\in\mathfrak m C_{\mathfrak q}$。

由 §1 习题 19 (a) 的迹插值判据，$B\subset P'(z)^{-1}C\subset C_{\mathfrak q}$。$C_{\mathfrak q}$ 自然嵌入 $B_{\mathfrak n}$，且其极大理想为 $B_{\mathfrak n}$ 极大理想的收缩。于是 $B\setminus\mathfrak n$ 中的元素在 $C_{\mathfrak q}$ 已可逆，故 $B_{\mathfrak n}=C_{\mathfrak q}$。特别地它的剩余域为 $k=A/\mathfrak m$，且 $\mathfrak nB_{\mathfrak n}=\mathfrak m B_{\mathfrak n}$。由剩余域相等可逐次提升，得到 $B_{\mathfrak n}=A+\mathfrak m^k B_{\mathfrak n}$：若 $b-a=\sum_j c_j b_j$，$c_j\in\mathfrak m^i$，将每个 $b_j$ 模 $\mathfrak m B_{\mathfrak n}$ 换成 $A$ 的代表，即把误差提高一阶。由于 $B/\mathfrak n^k$ 局部，$\mathfrak n^kB_{\mathfrak n}\cap B=\mathfrak n^k$。收缩上式得到 $B=A+\mathfrak n^k$。

**(b)** 由 $B_{\mathfrak n}=C_{\mathfrak q}$，若 $x\in \mathfrak m^k B_{\mathfrak n}\cap A$，取 $t\in C\setminus\mathfrak q$ 使 $tx\in\mathfrak m^k C$。在 $C$ 的幂基 $1,z,\ldots,z^{r-1}$ 中写 $t=\sum_i t_i z^i$。由 $\mathfrak q=(\mathfrak m,z)$ 得 $t_0\notin\mathfrak m$，而 $tx\in\mathfrak m^k C$ 给出 $t_0x\in\mathfrak m^k$。$t_0$ 在 $A$ 中可逆，故 $x\in\mathfrak m^k$，反向包含显然。

**(c)** 让 $L$ 遍历 $K'$ 中的有限 Galois 子扩张。在其整闭包 $C_L$ 中令 $\mathfrak m'_L=\mathfrak m'\cap C_L$。全分解群到 $\mathfrak m'_L$ 的有限分解群满射：先延拓任意有限层分解自同构，再用 $\operatorname{Gal}(K'/L)$ 作用把其送出的 $\mathfrak m'$ 拉回到 $\mathfrak m'$。这里该群在给定有限层理想上的传递性由有限 Galois 情形通过紧致性得到：逐个有限正规上层，送一个限制理想到另一个的自同构给出非空闭集，且这些闭集有有限交性质。故 $B$ 是有限层分解环 $B_L$ 的定向并，并且 $B_{\mathfrak n}=\bigcup_L(B_L)_{\mathfrak n_L}$，其中 $\mathfrak n_L=B_L\cap\mathfrak n$。第一个等式由 (a) 在包含给定元素的一层得到，第二个收缩式由 (b) 在包含分母和有限个表达式系数的一层得到。

**(d)** 写 $R=B_{\mathfrak n}$、$R_L=(B_L)_{\mathfrak n_L}$。以上已证明 $A/\mathfrak m^k\simeq R_L/\mathfrak m^kR_L\simeq R/\mathfrak m^k R$ 相容，且 $\mathfrak mR_L$ 是其极大理想。各 $R_L$ 是 Noether 局部环，因为在 (a) 写成 $A[z]$ 的局部化。故共同的完备化 $\widehat A$ 对每个 $R_L$ 忠实平坦，且内含 $R_L$（Krull 交定理）。这些嵌入相容，给出 $\phi:R\to\widehat A$。对任意理想 $\mathfrak a\subset R$，$\mathfrak a\widehat A$ 可由有限个 $a_1,\ldots,a_s\in\mathfrak a$ 生成。若 $x\in R$ 且 $\phi(x)\in\mathfrak a\widehat A$，取同时包含 $x$ 和各 $a_i$ 的有限层 $R_L$。忠实平坦性给出 $x\in(a_1,\ldots,a_s)R_L$。故
$\phi^{-1}(\mathfrak a\widehat A)=\mathfrak a=(a_1,\ldots,a_s)R$，证明 $R$ Noether。

---
