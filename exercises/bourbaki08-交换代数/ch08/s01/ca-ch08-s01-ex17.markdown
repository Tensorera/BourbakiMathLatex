## 题面

**第 17 题**

**a)** 令 A 为整环且 $f \in \mathrm{A}[\mathrm{T}], f \neq 0$。证明存在 $\mathrm{A}[\mathrm{T}]$ 的极大理想 m，使得 $f \notin \mathfrak{m}$（取一个包含 T.f-1 的极大理想）。

**b)** 令 A 为环。证明有 dim(Specmax(A[T])) $\geqslant$ dim(A) + 1。（令 $\mathfrak{p}_0\subset \mathfrak{p}_1\subset \cdots \subset \mathfrak{p}_n$ 为 A 的一条素理想链。考察链

$$
\mathfrak {p} _ {0} [ \mathrm{T} ] \subset \mathfrak {p} _ {1} [ \mathrm{T} ] \subset \mathfrak {p} _ {2} [ \mathrm{T} ] \dots \subset \mathfrak {p} _ {n} [ \mathrm{T} ] \subset (\mathfrak {p} _ {n}, \mathrm{T})
$$

它们是 A[T] 的素理想，并置

$$
\left\{ \begin{array}{l} \mathrm{U} _ {i} = \mathrm{V} (\mathfrak {p} _ {i} [ \mathrm{T} ]) \cap \operatorname{Specmax} (\mathrm{A} [ \mathrm{T} ]), \quad 0 \leqslant i \leqslant n \\ \mathrm{U} _ {n + 1} = \mathrm{V} (\mathfrak {p} _ {n}, \mathrm{T}) \cap \operatorname{Specmax} (\mathrm{A} [ \mathrm{T} ]). \end{array} \right.
$$

利用 $a$ ) 证明 $(\mathrm{U}_i)_{0 \leqslant i \leqslant n+1}$ 是 Specmax (A[T]) 的不可约闭子集严格递增序列。

**c)** 令 $k$ 为域，并令 S 为由 $k[\mathrm{X}, \mathrm{Y}]$ 中形如 $1 + \mathrm{X}g(\mathrm{X}, \mathrm{Y})$ 的元素组成的子集，令 $\mathrm{A} = \mathrm{S}^{-1}k[\mathrm{X}, \mathrm{Y}]$。

证明有 dim(Specmax(A)) = 1 且 dim(Spec(A)) = 2。推广到含有多个不定元的情形。

**d)** 证明对于每一对整数 $0 \leqslant n < m$，存在诺特环 A，使得 $\dim(\text{Specmax}(A)) = n$ 且 $\dim(\text{Specmax}(A[T])) = m$。

**e)** 令 A 为习题 13 中定义的诺特环。证明有 dim(Specmax(A)) = 1 且 dim(Specmax(A[T])) = $\infty$。

## 解答

**a)** 整环的多项式环中，$Tf-1$ 有正次数而不是单位。取包含它的极大理想，在其商中 $Tf=1$，所以 $f$ 不属于该理想。等价地，整环 $D$ 的 $D[T]$ 中，极大理想的交为零。

**b)** 对 $0\le i\le n$，$U_i$ 是 $(A/\mathfrak p_i)[T]$ 的极大谱。由 a)，它在该整环的不可约素谱中稠密，故不可约。链按题中定义是严格**递减**：对 $i<n$ 取 $\mathfrak p_{i+1}\setminus\mathfrak p_i$ 中的元素，在 $(A/\mathfrak p_i)[T]$ 中用 a) 找到避开它的极大理想。对最后一步同样可用 a) 找到避开 $T$ 的点。
不过 $U_{n+1}$ 本身未必不可约（它是 $\operatorname{Specmax}(A/\mathfrak p_n)$；例如整环取有两个极大理想的半局部整环时可约）。从中取一个极大点 $\mathfrak m$，则 $\{\mathfrak m\}\subsetneq U_n\subsetneq\cdots\subsetneq U_0$ 已是长度 $n+1$ 的不可约闭集链，故得到所需的维数下界。

**c)** 所有极大理想都含 $X$，因为对任意 $h/s\in A$，$1-Xh/s=(s-Xh)/s$ 可逆。故极大谱同胚于 $\operatorname{Specmax} k[Y]$，维数一。整谱维数至多二（由局部化），而 $(0)\subset (X)\subset (X,Y)$ 各项均不遇 $S$，给出维数二。对 $d\ge1$ 个变量，仍以第一个变量定义 $S$，同理整谱维数 $d$，极大谱维数 $d-1$。

**d)** 设 $R=k[X_1,\ldots,X_{m-1}]$，$I=(X_1,\ldots,X_{m-1-n})$（若指标为零则 $I=0$），取 $A=(1+I)^{-1}R$。同 c)，$IA$ 包含于 Jacobson 根，极大谱与 $R/I$ 的极大谱同胚，维数 $n$。整谱维数 $m-1$，因为坐标理想链一直到全体变量生成的极大理想，全部不遇 $1+I$。$A$ Noether，$A[T]$ 是 $m$ 元多项式环的局部化，所以其极大谱维数至多 $m$；b) 给出反向下界 $m$。

**e)** 第 13 题的环有无穷多个极大理想，且任一非零元素只落在有限多个中。所以其极大谱恰有余有限拓扑，整个空间不可约，而每个真不可约闭集是单点，维数一。整谱维数无穷，故由 b) 其多项式环的极大谱维数无穷。

---
