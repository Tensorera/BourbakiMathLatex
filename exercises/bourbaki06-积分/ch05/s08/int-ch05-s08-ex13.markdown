## 题面

设 $(T_{\iota})_{\iota \in I}$ 为一族紧空间，且对每个 $\iota \in I$，设 $\mu_{\iota}$ 为 $T_{\iota}$ 上总质量等于 1 的正测度。设 $T$ 为乘积空间 $\prod_{\iota \in I} T_{\iota}$，

$\mu$ 为 T 上的乘积测度 $\bigotimes \mu_{\iota}$（Ch. III, §4, No. 5）。

**a)** 对每个 $\iota \in I$，设 $K_{\iota}$ 为 $T_{\iota}$ 的紧子集；证明若 $K = \prod_{\iota \in I} K_{\iota}$，则 $\mu(K) = \prod \mu_{\iota}(K_{\iota})$。

**b)** 设 M 为 T 的紧子集。证明存在 I 的可数子集 J，使得令 H = I - J，$T_{J} = \prod_{\iota \in J} T_{\iota}$，$\mu_{J} = \bigotimes_{\iota \in J} \mu_{\iota}$，$T_{H} = \prod_{\iota \in H} T_{\iota}$ 时，有 $M \subset N \times T_{H}$，其中 N 是 $\mu_{J}$ -可测的 $T_{J}$ 子集，且 $\mu_{\mathrm{J}}(\overline{\mathrm{N}}) = \mu(\mathrm{M})$。（指出：对每个 n > 0，存在 M 的一个开邻域，它是有限个初等集的并，其测度与 $\mu(\mathrm{M})$ 之差小于 1/n。）由此推出：对几乎每个 $x \in N$，截面 $\mathrm{M}(x) \subset \mathrm{T}_{\mathrm{H}}$（当把 T 与乘积 $T_{J} \times T_{H}$ 等同时）包含诸测度 $\mu_{\iota}$（$\iota \in H$）的支集的乘积（利用 Lebesgue--Fubini 定理）。

**c)** 证明：若 I 可数，且对每个 $\iota \in I$，$A_{\iota}$ 是 $\mu_{\iota}$ -可测的 $T_{\iota}$ 子集，则集合 $A = \prod_{\iota \in I} A_{\iota}$ 是 $\mu$ -可测的，且 $\mu(A) = \prod_{\iota \in I} \mu_{\iota}(A_{\iota})$。

**d)** 假设 I 不可数。对每个 $\iota \in I$，设 $A_{\iota}$ 为 $\mu_{\iota}$ -可测的 $T_{\iota}$ 子集。为使 $A = \prod_{\iota \in I} A_{\iota}$ 是 $\mu$ -可测的，必须且只需处于

下述两种情形之一：$1^{\circ}\prod_{\iota \in I}\mu_{\iota}(A_{\iota}) = 0;2^{\circ}A_{\iota}$ 包含测度

$\mu_{\iota}$ 的支集，但可能除去属于 I 的某个可数子集的指标 $\iota$。在这两种情形的每一种，$\mu(A) = \prod_{\iota \in I} \mu_{\iota}(A_{\iota})$。（假设不处于前述两种情形的任一种，

证明可化归于 $\mu_{\iota}(\mathrm{A}_{\iota}) = 1$（对所有 $\iota \in \mathrm{I}$）的情形。利用 $b$，证明 A 与 T-A 都不能包含具有非零测度的紧集。）

## 解答

**a)** 对有限 $J\subset I$，柱集 $C_J=\bigcap_{j\in J}\operatorname{pr}_j^{-1}(K_j)$ 紧且测度是 $\prod_{j\in J}\mu_j(K_j)$。这些紧集递减至 $K$。给定 $K$ 的开外包，紧致性保证其中包含某个 $C_J$，故由外正则性
\[
\mu(K)=\inf_{J\subset I,\ J\text{ 有限}}\mu(C_J)=\prod_{i\in I}\mu_i(K_i).
\]

**b)** 取 $M$ 的开外包 $U_n$，使 $\mu(U_n)<\mu(M)+1/n$。利用柱形基和 $M$ 的紧致性，可把 $U_n$ 缩成一个有限并的开柱集而仍覆盖 $M$。收集所有这些柱集使用的坐标得到可数 $J$。令 $N=\operatorname{pr}_J(M)$，它紧，且 $M\subset N\times T_H\subset\bigcap_n U_n$。于是 $\mu_J(\overline N)=\mu_J(N)=\mu(M)$。若预先指定了任何可数坐标集，也可把它加入 $J$，同一证明仍成立。现在 Fubini 表明对几乎每个 $x\in N$，闭截面 $M(x)$ 在 $T_H$ 中有全测度，故包含 $\operatorname{supp}\mu_H$。正测度开柱集的计算给出 $\operatorname{supp}\mu_H=\prod_{i\in H}\operatorname{supp}\mu_i$。

**c)** 有限坐标可测矩形的测度是各因子测度之积，由逐次乘积积分得出。对可数 $I$，$A$ 是一列这种柱集的递减交；由可测性及有限测度的从上连续性得结论。

**d)** 写 $a_i=\mu_i(A_i)$，$a=\inf_{J\text{ 有限}}\prod_{i\in J}a_i$。若 $a=0$，取有限集 $J_n$ 使这些柱集的测度趋零，故 $A$ 包含于可测零集。若除可数 $J$ 外都含各自的支集，则 $A$ 与只在 $J$ 上施加条件的柱集之差，包含于开零集
\[
T\setminus\left(T_J\times\prod_{i\notin J}\operatorname{supp}\mu_i\right)
\]
（由 **a)** 它的测度为零）。于是 **c)** 给出测度 $a$。

剩下设 $a>0$ 且不可数多个 $A_i$ 缺少支集中的点。令 $J_0=\{i:a_i<1\}$。对每个 $m$，只有有限多个 $a_i\le1-1/m$，否则有限乘积的下确界为零，所以 $J_0$ 可数。只在 $J_0$ 上施加条件的可测柱集 $B$ 质量为 $a$。若有正测度紧集 $M\subset A$，在 **b)** 的可数 $J$ 之外选择一个 $A_i$ 缺少支集点的指标；任一含全部支集乘积的截面与 $M\subset A$ 矛盾。若有正测度紧集 $M\subset B\setminus A$，在 **b)** 中取 $J\supset J_0$。由于 $M\subset B$ 且 $J\setminus J_0$ 可数并且其对应条件各为全测度，可选 $x\in N$ 满足 $J$ 的全部条件，且截面 $M(x)$ 含全部支集乘积。对 $i\notin J$，$A_i$ 与支集交集为全测度，因而可从每个交集选一点，这在 $M(x)$ 中给出 $A$ 中的点，矛盾。故 $A$ 与 $B\setminus A$ 都无正测度紧子集。若 $A$ 可测，这两个集合由内正则性都为零，与 $\mu(B)=a>0$ 矛盾。

---
