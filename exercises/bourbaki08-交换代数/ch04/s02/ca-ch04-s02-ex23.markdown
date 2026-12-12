## 题面

**第 23 题** ¶

设 A 是环。若 A-模 E 是有限生成的，且 E 的每个子模在 E 中都有一个准素分解，则称 E 为 Lasker 模。

**(a)** 要使有限生成 A-模 E 是 Lasker 模，必须且只需它满足下面两条公理：

$(\mathbf{LA}_{\mathbf{I}})$ 对每个子模 $\mathbf{F}$ （$\mathbf{E}$ 的）及每个素理想 $\mathfrak{p}$ （$\mathbf{A}$ 的），$\mathbf{F}$ 关于 $\mathfrak{p}$ 在 $\mathbf{E}$ 中的饱和都形如 $\mathbf{F}:(a)$ ，其中某个 $a\notin\mathfrak{p}$ 。

$(\mathbf{L}\mathbf{A}_{\mathrm{II}})$ 对每个子模 $\mathbf{F}$ （$\mathbf{E}$ 的），每个递减序列 $(\mathrm{sat}_{\mathbf{S}_{n}}(\mathbf{F}))$ （其中 $(\mathbf{S}_{n})$ 是 $\mathbf{A}$ 的乘性子集的任意递减序列）都是平稳的。

（为证条件充分，先用 $(\mathrm{LA}_{\mathrm{I}})$ 及习题 18 (a) 与 22 (a) 证明：对 E 的每个子模 F，存在 E 的子模 Q，它关于某个理想 $p \supset F: E$ 是准素的，且存在子模 $G = F + aE$ ，其中 $a \notin p$ ，使得 $F = Q \cap G$ 。然后用反证法论证：证明这时将存在无穷序列 $(\mathbf{Q}_{n})$ （由 E 的 $p_{n}$ -准素子模组成）与 E 的子模的严格递增序列 $(\mathbf{G}_{n})$ ，使得若记 $H_{n} = Q_{1} \cap Q_{2} \cap \cdots \cap Q_{n}$ ，则：(1) $F = H_{n} \cap G_{n}$ ；(2) $G_{n}$ 在含 $G_{n-1}$ 且使 $\mathbf{F} = \mathbf{H}_n \cap \mathbf{G}$ 的诸子模 G 之中是极大的；(3) 存在 $a_n \notin p_n$ 使 $a_n \mathrm{E} \subset \mathrm{G}_n$ 。再证明，若 $\mathrm{S}_n = \bigcap_{1 \leqslant i \leqslant n} (\mathrm{A} - p_i)$ ，则 $\mathrm{S}_n$ 与 $\mathrm{G}_n: \mathrm{E}$ 相交，并由此推出 $\operatorname{sat}_{\mathrm{S}_n}(\mathrm{F}) = \mathrm{H}_n$ 。最后借助 $(\mathrm{LA}_{\mathrm{II}})$ 完成证明。）

\* (b) 给出一个环 A 的例子，使得 A-模 A 不满足 $(\mathrm{LA}_{\mathrm{I}})$ ，但其中每个理想 $a \subset A$ 都不可约，且 A 的所有乘性子集 S 的饱和 $\operatorname{sat}_{\mathrm{S}}(a)$ 组成的集是有限的（参见习题 19）。 *

**(c)** 设 K 是域，$B = K[[X]]$ 是 K 上的形式幂级数代数，m 是 B 中由无常数项的形式幂级数组成的极大理想。在乘积代数 $B^{N}$ 中，考虑由 1 与理想 $n = m^{(N)}$ 生成的子代数 A。证明在 A 中，异于 n 的素理想只有那样的理想，它们是 n 中除一个分量理想外所有分量理想的直和；于是 A 的素理想的严格递增序列至多含两个元素。设 $a \neq A$ 是 A 的理想，S 是 A 的不与 a 相交的乘性子集；若 $a_{n}$ （相应地 $S_{n}$ ）是 a（相应地 S）在 $B_{n}$ （$B^{N}$ 的第 n 个因子）上的投影，证明 $\text{sat}_{S}(a)$ 是诸理想 $\text{sat}_{S_{n}}(a_{n})$ 的直和（注意，若 $s \in S$ ，$s_{n} \in S_{n}$ 是 s 的第 n 个投影，且 $x_{n} \in \text{sat}_{S_{n}}(a_{n})$ 使得 $s_{n}x_{n} \in a_{n}$ ，则 $s^{2}x_{n} \in a$ ）。由此推出 A 满足公理 $(\mathbf{LA}_{\mathbf{I}})$ 但不满足 $(\mathbf{LA}_{\mathbf{II}})$ （用习题 20 (b)）。

**(d)** 证明：若 A-模 E 满足公理 $(\mathrm{LA}_{\mathrm{I}})$ ，则 E 的每个子模都是 E 中一个准素子模族（有限或无限）的交（像 (a) 中那样论证，用超限归纳法）。

**(e)** 设 E 是有限生成 A-模，$E' \subset E$ 是有限生成子模。要使 E 是 Lasker 模，必须且只需 $E'$ 与 $E/E'$ 都是 Lasker 模。特别地，若 A 是 Lasker 环，则每个有限生成 A-模都是 Lasker 模。若 E 是 Lasker A-模，则对 A 的每个乘性子集 S，$S^{-1}E$ 是 Lasker $S^{-1}A$ -模。

## 解答

**(a)** 若 $E$ 是 Lasker 模，按第 20 题，对任何 $F$、任何乘性集，饱和只可能是在有限准素分解中保留若干分量所得之交，且可写作 $F:(a)$，其中 $a$ 属于该乘性集。取素理想的补集即得 $(\mathrm{LA}_{\mathrm I})$，有限种可能性交给 $(\mathrm{LA}_{\mathrm{II}})$。

反之，对于真子模 $F$，取 $\operatorname{Ass}_f(E/F)$ 的一个极小元 $\mathfrak p$，存在性来自有限生成性：支撑为 $V(\operatorname{Ann}(E/F))$，其极小素均为弱伴随。由第 18 题，$F$ 关于 $\mathfrak p$ 的饱和 $Q$ 为 $\mathfrak p$-准素；由第一公理，$Q=F:(a)$、$a\notin\mathfrak p$，于是第 22 题给 $F=Q\cap(F+aE)$。又 $aE\not\subseteq F$，因为 $\mathfrak p\supseteq F:E$。

若某 $F$ 无有限准素分解，令 $H_0=E,G_0=F$，重复对 $G_{n-1}$ 使用上一构造，得 $G_{n-1}=Q_n\cap(G_{n-1}+a_nE)$，其中 $Q_n$ 为 $\mathfrak p_n$-准素且 $a_n\notin\mathfrak p_n$。设 $H_n=H_{n-1}\cap Q_n$，取 $G_n$ 为包含 $G_{n-1}+a_nE$ 且满足 $F=H_n\cap G_n$ 的极大子模，Zorn 引理适用因为链之并仍满足交条件。$G_n$ 仍不能有有限分解，否则 $F$ 也有。而 $G_n$ 严格增大，$H_n$ 因 $G_{n-1}$ 的极大性而严格缩小。设 $S_n=\bigcap_{i\le n}(A\setminus\mathfrak p_i)$。对每个 $i\le n$，$G_n:E$ 含 $a_i$ 且 $a_i\notin\mathfrak p_i$，故有限素理想避让给 $s\in S_n\cap(G_n:E)$。$H_n$ 对 $S_n$ 饱和，而 $G_n$ 的 $S_n$-饱和为 $E$。故 $\operatorname{sat}_{S_n}(F)=H_n$，和第二公理矛盾。

**(b)** 取第 19 题的高度二赋值域的赋值环。其理想全序，故每个真理想都不可约。该环的任一非零局部化仍为局部赋值环；若其极大理想收缩为 $\mathfrak q$，$A\setminus\mathfrak q$ 的元素在局部化中均已可逆，故此局部化就是 $A_\mathfrak q$。谱只有三个点，因此任一理想的饱和仅有限种（若允许乘性集含零，还可有全体）。但取 $I=tA$，$t$ 的值 $\gamma$ 为外层正值，并在外层素 $\mathfrak p$ 处饱和。任给 $s\notin\mathfrak p$，其值 $\delta\in\Gamma_1$。选内层正值 $\epsilon$，取 $x$ 的值为 $\gamma-\delta-\epsilon$，则 $x$ 在 $I$ 的 $\mathfrak p$-饱和内（可乘值为 $\delta+\epsilon$ 的内层元），但 $s x$ 的值 $\gamma-\epsilon<\gamma$，不在 $I$。因此饱和不可能是任何单个 $I:(s)$，第一公理失败。

**(c)** 写 $A=K\cdot1+\bigoplus_i\mathfrak m_i$，各 $\mathfrak m_i$ 位于第 $i$ 坐标。共同常数项非零时，各形式级数逐坐标取逆仍只在有限处异于同一常数，故 $A$ 局部，极大理想为 $\mathfrak n=\bigoplus_i\mathfrak m_i$。若素理想不等于 $\mathfrak n$，某个 $\mathfrak m_i$ 的元素不在其中；它与其他各坐标相乘为零，故其他各 $\mathfrak m_j$ 全在其中。模去 $\mathfrak p_i=\bigoplus_{j\ne i}\mathfrak m_j$ 后商为 $K[[X]]$，只有零素与极大素。故 $\mathfrak p_i$ 正是所列的全部其他素理想。

原文的一般直和公式不成立：取 $S=\{1\}$ 和 $\mathfrak a=A(X_1+X_2)$，其中 $X_i$ 是第 $i$ 坐标的 $X$。这两个投影都是 $(X)$，但 $X_1\notin\mathfrak a$，因为第 $1,2$ 坐标的一次系数在 $\mathfrak a$ 中必须相同。故饱和 $\mathfrak a$ 不等于投影的直和。可用下面的正确公式：若 $S$ 全是单位，饱和就是 $\mathfrak a$；若 $S$ 含非单位且不交 $\mathfrak a$，则
$$
\operatorname{sat}_S(\mathfrak a)=\bigoplus_i\bigl(\mathfrak m_i\cap\operatorname{sat}_{S_i}(\mathfrak a_i)\bigr).
$$
一向包含因饱和只含非单位。反向对一个孤立坐标 $x_i$ 取见证 $s\in S$，可再乘 $S$ 中一个非单位使 $s\in\mathfrak n$。由 $s_i x_i\in\mathfrak a_i$，在 $\mathfrak a$ 中取同第 $i$ 坐标的代表，再乘孤立坐标 $s_i\in\mathfrak m_i$，得到 $s^2 x_i\in\mathfrak a$。有限个孤立坐标相加即得反向。

关于 $\mathfrak n$ 的饱和就是原理想，取冒号 $(1)$。关于 $\mathfrak p_i$ 的局部化为 $K((X))$，因为其他坐标被 $X_i$ 消去，且第 $i$ 坐标的每个非零元可作分母。若 $\mathfrak a_i=0$，饱和为 $\mathfrak p_i=\mathfrak a:(X_i)$；若 $\mathfrak a_i\ne0$，取 $s\in\mathfrak a$ 的非零第 $i$ 坐标，饱和与 $\mathfrak a:(s)$ 均为 $A$。故 $(\mathrm{LA}_{\mathrm I})$ 成立。反之取 $S_n=\bigcap_{i\le n}(A\setminus\mathfrak p_i)$，则 $\operatorname{sat}_{S_n}(0)=\bigoplus_{i>n}\mathfrak m_i$：乘在前 $n$ 个坐标均非零的元素不能零化那几个坐标中的非零项，而 $X_1+\cdots+X_n\in S_n$ 零化整个尾部。这个严格下降列否定 $(\mathrm{LA}_{\mathrm{II}})$。

**(d)** 对每个 $x\notin F$，由 Zorn 取含 $F$ 而不含 $x$ 的极大子模 $Q_x$。它不可约，因为任何两个严格较大子模都含 $x$。第一公理使该子模满足第 22 题 (c) 的 $(\beta)$，故 $Q_x$ 准素。每个 $x$ 被对应项排除，所以 $F=\bigcap_{x\notin F}Q_x$。这个证明无需有限生成性，且允许无限交。

**(e)** 有限生成子模和商继承 Lasker 性：把环境中的有限准素分量限制到子模，或把含待分解子模的分量传到商；凡限制后为整个子模的分量忽略。反向对任意 $F\subseteq E$，置 $L=E/F$，有短正合列，子模 $U=(E'+F)/F$ 与商 $V=E/(E'+F)$ 分别是两个给定 Lasker 模的商。故它们都有限生成且 Lasker，因而 $\operatorname{Ass}_f(L)\subseteq\operatorname{Ass}_f(U)\cup\operatorname{Ass}_f(V)$ 有限。

若 $N$ 是 $L$ 的 $S$-挠子模，其在 $V$ 的像被 $S$ 的某个元素 $s$ 统一零化，由第 20 题 (b)。于是 $sN$ 落在 $U$ 的 $S$-挠子模内，又被某个 $t\in S$ 统一零化。故 $N=0:(st)$，得第一公理。对递减的 $S_n$，它们与有限集合 $\operatorname{Ass}_f(L)$ 中各素理想的相交模式终究稳定。若 $S'\subseteq S$ 且模式相同，则两挠子模 $N'\subseteq N$ 相等：否则 $N/N'$ 非零，其弱伴随素因它嵌在 $L/N'$ 而属于 $\operatorname{Ass}_f(L)$ 且不交 $S'$，又因它为 $S$-挠而交 $S$，矛盾（§1 第 17 题 (e)）。因此第二公理也成立，(a) 给 $E$ Lasker。$A$ 自身 Lasker 时，有限直和与商给任一有限生成模 Lasker。最后局部化模的任一子模都是其收缩的局部化，局部化有限准素分解并去掉变为全体的分量，便得局部化仍 Lasker。

---
