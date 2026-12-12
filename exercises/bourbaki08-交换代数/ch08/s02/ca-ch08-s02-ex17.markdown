## 题面

**第 17 题**

令 A 为整环。置 $n_k(A) = \dim(A[X_1, ..., X_k])$，其中 $k \geqslant 0$ 为整数。令 D 为整数序列 $(n_i)_{i \geqslant 0}$ 的集合：存在整环 A，使得 $n_i = n_i(A)$ 对每个整数 $i \geqslant 0$ 都成立。

**a)** 证明不等式

$$
\sup \left(n _ {0} (\mathrm{A}) + i + 1, n _ {i} (\mathrm{A}) + 1\right) \leqslant n _ {i + 1} (\mathrm{A}) \leqslant \inf \left(2 n _ {i} (\mathrm{A}) + 1, 2 ^ {i + 1} \left(n _ {0} (\mathrm{A}) + 1\right) - 1\right).
$$

**b)** 证明以 1, 2 开头且属于 D 的整数序列只有序列 $n_{i}=i+1$。（令 A 满足 $n_{0}(A)=1$，$n_{1}(A)=2$。根据习题 6，第~84页，A 的整闭包是 Prüfer 环。使用习题 6, c)，第~84页得出结论。）\\

**c)** 证明不等式

$$
n _ {0} (\mathrm{A}) + i \leqslant n _ {i} (\mathrm{A}) \leqslant (n _ {0} (\mathrm{A}) + 1) (i + 1) - 1.
$$

由此推出，若 $n_0(\mathbf{A}) = 0$，则 $n_i(\mathbf{A}) = i$ 对每个 $i \in \mathbf{N}$ 都成立。

**d)** 证明差序列 $n_{i+1}(\mathbf{A}) - n_i(\mathbf{A})$ 最终稳定。

**e)** 采用习题 7，第~84页的记号。令 δ 为 L' 在 L 上的超越次数。则：

**(i)** 若 $\delta = 0$，则 $n_i(A) = n_i(B) + 1$ 对每个 $i$ 都成立。

**(ii)** 若 $1 \leqslant \delta < \infty$，则 $n_i(A) = n_i(B) + i + 1$ 对 $0 \leqslant i \leqslant \delta$ 成立，并且 $n_i(A) = n_i(B) + \delta + 1$ 对 $i \geqslant \delta$ 成立。

**(iii)** 若 $\delta = \infty$，则 $n_i(A) = n_i(B) + i + 1$ 对每个 $i$ 都成立。

（关于 D 中元素的刻画，可参见 T. Parker，《Amer. J. Math.》97（1975），第 308–311 页。）

## 解答

**(a)** 将素链扩张到多一个变量的多项式环，再在末尾加入该变量，得到 $n_{i+1}\ge n_i+1$，迭代还得到 $n_{i+1}\ge n_0+i+1$。对任一整环 $D$，$D[X]$ 的素链中收缩到固定素理想 $\mathfrak p$ 的一段，在 $\kappa(\mathfrak p)[X]$ 中仍是严格素链，故这一段至多由两个素理想组成。若 $\dim D=d$，不同收缩至多 $d+1$ 个，所以 $\dim D[X]\le2d+1$。应用到 $D=A[X_1,\ldots,X_i]$ 给出 $n_{i+1}\le 2n_i+1$；迭代该界又得 $n_{i+1}\le 2^{i+1}(n_0+1)-1$。

**(b)** 由习题 6，若 $n_0=1,n_1=2$，$A$ 的整闭包 $\bar A$ 是 Prüfer 环。整扩张在添变量后仍整，故 $A,\bar A$ 的维数序列相同。对 $\bar A$ 应用习题 6(c) 得 $n_i=1+i$。该序列确可取离散赋值环实现。

**(c)** 下界同 (a)。计数时直接在 $A[X_1,\ldots,X_i]$ 中作纤维分段：每个固定收缩的段在 $\kappa(\mathfrak p)[X_1,\ldots,X_i]$ 中至多含 $i+1$ 个素理想，而收缩至多有 $n_0+1$ 个。因此链长至多 $(n_0+1)(i+1)-1$。当 $n_0=0$ 两界相同，给出 $n_i=i$。

**(d)** 若赋值维数有限，由习题 16(d)，$n_i=i+\dim_{\rm v}A$ 对充分大的 $i$ 成立，故差最终恒为 $1$。一般可用 Arnold–Gilmer 的维数序列结构定理：任一有限维环的维数序列是有限多列整数序列的逐项最大值，这些序列各自的相邻差为有下界的非增正整数列。因此每列从某处起为仿射序列 $a_j i+b_j$。有限个这样的序列取逐项最大值时，充分大的指标上由斜率最大的列决定；斜率相同者取截距最大的一个。所以最大值的相邻差最终常数。这也覆盖有限 Krull 维数而赋值维数无穷的情形。[Arnold–Gilmer, The Dimension Sequence of a Commutative Ring](https://doi.org/10.2307/2373549)

**(e)** 设 $i=m$。记 $R=A[X_1,\ldots,X_m]$、$U=V[X_1,\ldots,X_m]$、$I=\mathfrak m_V U=\mathfrak p R$，这是两环的共同理想，$R/I=B[X_1,\ldots,X_m]$。不包含 $I$ 的 $R$ 素理想与 $U$ 中不含 $I$ 的素理想对应，且收缩到 $A$ 为零：对其中任一理想选 $\alpha\in\mathfrak p$ 在它之外，有 $\alpha U\subset R$，故 $R[1/\alpha]=U[1/\alpha]$；而 $A$ 的非零素理想均包含 $\mathfrak p$（习题 7）。因此完全不包含 $I$ 的链长至多 $m$。

考虑一条经过包含 $I$ 的素理想的链。设 $Q$ 是链上第一个包含 $I$ 的项，$\bar Q$ 为其在 $B[X_1,\ldots,X_m]$ 中的像。若 $Q$ 已是链首，下界之外所需的上界直接由商环维数给出。否则令 $P$ 为 $Q$ 之前的一项，紧邻 $Q$，令 $\widetilde P$ 为其在 $U$ 中的对应素理想。因为 $P\cap A=0$，两者高度均由在分式域上局部化计算，故相等。$\widetilde P$ 在 $U/I=L'[X_1,\ldots,X_m]$ 中的像理想收缩到 $B[X_1,\ldots,X_m]$ 后包含于 $\bar Q$：一个像在 $B[X]$ 中的元素可由 $\widetilde P$ 中多项式提升，而该提升的系数都落在 $A$，故它属于 $P$。于是该像理想和 $B[X]\setminus\bar Q$ 不交。局部化后取一个包含它的素理想，再收缩，得到 $L'[X]$ 中的素理想 $Q'$，其收缩 $Q_0$ 包含于 $\bar Q$。

$Q'$ 在 $U$ 中的逆像严格包含 $\widetilde P$ 且含一致化元，逆像的高度为 $1+\operatorname{ht}(Q')$（离散赋值环上的平坦局部维数公式）。于是 $\operatorname{ht}(P)\le\operatorname{ht}(Q')$。又以超越次数计算域上多项式环的素理想高度，得 $\operatorname{ht}(Q')\le\operatorname{ht}(Q_0)+\delta$ 当 $\delta$ 有限：$Q_0$ 在 $L[X]$ 中的扩张是 $Q'$ 的收缩，且 $L'[X]/Q'$ 的分式域里同时包含 $L'$ 与 $L[X]/Q_0 L[X]$ 的分式域。若 $Q$ 后还有 $h$ 步，则 $\operatorname{ht}(Q_0)+h\le n_m(B)$。若 $\delta<m$，原链长因此至多 $\operatorname{ht}P+1+h\le n_m(B)+\delta+1$；若 $\delta\ge m$，直接用 $\operatorname{ht}P\le m$ 得链长至多 $n_m(B)+m+1$。故统一上界为 $n_m(B)+\min(m,\delta)+1$。

对下界，取 $t_i\in L'$，在 $V$ 中取提升 $x_i$，令 $P$ 为 $X_i\mapsto x_i$ 的求值核在 $R$ 中的收缩，则 $\operatorname{ht}P=m$。$(P+I)/I$ 正是 $B[X]\to B[t_1,\ldots,t_m]$ 的核：若 $f$ 的约化在 $t$ 处为零，则 $f(x)\in\mathfrak m_V$，从 $f$ 减去此常数便得到 $P$ 中的一个提升。故 $P+I$ 为素理想，严格包含 $P$。再接上 $B[t_1,\ldots,t_m]$ 的素链，得 $n_m(A)\ge m+1+\dim B[t_1,\ldots,t_m]$。由习题 14 对 $L'/L$ 取上确界，右侧达到 $n_m(B)+\min(m,\delta)+1$。所以这就是精确值，分别代入 $\delta=0$、有限正数或无穷，即得 (i)–(iii)。

---
