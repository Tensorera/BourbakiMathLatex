## 题面

**第 7 题**

设 A 为诺特环，$\mathcal{F} = (\mathcal{F}_i)_{i\in \mathbf{Z}}$ 为 A 的递减滤过，使得 $\mathcal{F}_0 = \mathbf{A}$、$\mathcal{F}_1 \neq \mathbf{A}$，且 A-代数 $\mathbf{B} = \sum_{i=1}^{\infty} \mathcal{F}_i v^{-i}$ 是有限型的。

我们拟证明 $\dim(B) = \dim(A) + 1$，并利用这一事实推广 § 6, no. 3, 命题 5 的推论。将使用前面两个习题的结果。

**a)** 设 M 为 B 的极大理想。证明有

$$
\operatorname{ht} (\mathfrak {M}) \leqslant \dim (\mathrm{A}) + 1,
$$

并由此推出不等式

$$
\dim (\mathbf {B}) \leqslant \dim (\mathbf {A}) + 1.
$$

**b)** 利用 A[v]-模 A[v, $v^{-1}$ ]/A[v] 的每个元素都被 v 的某个幂消去这一事实，证明有

$$
\dim (\mathrm{A} [ v, v ^ {- 1} ]) = \dim (\mathrm{A} [ v ]) = \dim (\mathrm{A}) + 1,
$$

并推出 $\dim(\mathbf{B}) \geqslant \dim(\mathbf{A}) + 1$，从而最终有 $\dim(\mathbf{B}) = \dim(\mathbf{A}) + 1$（可以使用环 $\mathbf{A}[v, v^{-1}]$ 是 $\mathbf{B}$ 的分式环这一事实）。c) 证明 $\mathbf{B}$ 的极小素理想是如下形式的理想：

$$
\sum_ {i \in \mathbf {Z}} \left(\mathfrak {p} \cap \mathcal {F} _ {i}\right) v ^ {- i}
$$

其中 p 是 A 的极小素理想。

**d)** 证明 $v\mathbf{B} \neq \mathbf{B}$，且 $v$ 不属于 B 的任何极小素理想。推出不等式 $\dim(\mathbf{B}/v\mathbf{B}) \leqslant \dim(\mathbf{A})$（可以使用 § 1 及 § 3, no. 3, 命题 4 的推论 1）。

**e)** 现在假设 A 存在包含 $\mathcal{F}_1$ 的极大理想 m，且 ht(m) = dim(A)。证明在此情形下有 dim(B/vB) ≥ dim(A)，因而 dim(B/vB) = dim(A)。（可以归约到 A 为极大理想 m 的局部环的情形，证明由 v 和 $\sum_{i\in\mathbf{Z}}(\mathcal{F}_i\cap m)v^{-i}$ 生成的 B 的理想 M 是高度为 dim(A) + 1 的 B 的极大理想，并在 M 处局部化 B。）

**f)** 若 A 为诺特局部环，且 F 为 A 的递减滤过，使得 $F_{0} = A$、$F_{1} \neq A$，则有等式

$$
\dim (\operatorname{gr} (A)) = \dim (A).
$$

## 解答

$B$ 按原题定义为 $\bigoplus_{i\in\mathbf Z}\mathcal F_i v^{-i}$，否则题面写成仅正次的和就没有单位及所用的 $v$。以下先用有限型假设。

**a)、c)** 方便先证 c)。$v$ 在 $B$ 上非零因子（它在 Laurent 多项式环内是单位），故不在 $B$ 的任何极小素中，因为 $B$ 是 Noether。$B[v^{-1}]=A[v,v^{-1}]$，其极小素为 $\mathfrak pA[v,v^{-1}]$，$\mathfrak p$ 取遍 $A$ 的极小素。收缩正给所写的公式。模掉每个这样的 $P$，$B/P$ 是有限型整 $A/\mathfrak p$-代数，且介于 $(A/\mathfrak p)[v]$ 和 Laurent 环之间，故相对超越次为 $1$（习题 5）。由习题 6(a) 的整环版，任意 $\operatorname{ht}(M/P)\le\dim(A/\mathfrak p)+1$。对包含在 $M$ 下的极小 $P$ 取最大，得 a) 的两不等式。

**b)** Noether 环的多项式维数为 $\dim A+1$，Laurent 环作为局部化至多此维数。对 $A$ 中任一素链把各素逐项扩张到 Laurent 环，再在顶端添 $(\mathfrak m,v-1)$（可先把顶端延到极大），给长度加一。故两者等维。又 Laurent 环是 $B[v^{-1}]$，所以 $\dim B$ 至少此数，结合 a) 得等号。

**d)** $B/vB\simeq\operatorname{gr}_{\mathcal F}(A)$，且其零次含非零 $A/\mathcal F_1$，故 $vB\ne B$。由 c) 没有极小素含 $v$，于是 $B/vB$ 的任意素链可在 $B$ 中于底下再添一步，故其维数至多 $\dim A$（$\dim A$ 无穷时此上界平凡）。

**e)** 取题称 $\mathfrak m$，令 $M$ 为把零次系数模 $\mathfrak m$、其余次数都送零的映射的核。此为环同态，因为正次系数均落在 $\mathcal F_1\subseteq\mathfrak m$，相反次数乘积对零次的贡献都被杀掉。其商为 $A/\mathfrak m$。它也是提示所述理想。把 $A$ 中到 $\mathfrak m$ 的最长素链扩张到 Laurent 环再收缩至 $B$，链仍严格（看常数），且都含于 $M$。链末不含 $v$，而 $M$ 含它，故可再添一步，得 $\operatorname{ht}M=\dim A+1$。在 $B_M$ 中，Krull 主理想维数不等式给 $\dim B_M/vB_M\ge\dim B_M-1$。由 d) 合并得等号。

**f)** 若延续题首的有限型假设，局部环的极大理想满足 e) 的条件，联用 a)–e) 即得。如果 f) 意在声称任意过滤，则不成立，甚至对分离过滤也如此：取 $A=k[[t]]$，$i\ge1$ 时 $\mathcal F_i=(t^{\lceil\sqrt i\rceil})$。平方根上取整是次可加的，故是乘法过滤；它分离。相伴分次环中正次只在 $i=r^2$ 出现，且对应 $t^r/t^{r+1}$。两个正次项的积为零，因为 $r^2+s^2+1\le(r+s)^2$。所以其正次理想平方为零，商为 $k$，维数为零，而 $\dim A=1$。

---
