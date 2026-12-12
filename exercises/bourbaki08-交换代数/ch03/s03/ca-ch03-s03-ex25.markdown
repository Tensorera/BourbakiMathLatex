## 题面

**第 25 题** ¶

设 A 为主理想环（习题 24），a 为 A 的非零双边理想，且 a 为 a 中具有习题 24 (f) 所述性质的一个元素。令 P\{M\} 表示如下性质：M 是左 A-模，且 M 的每个有限生成子模都被 a 的某个幂湮灭。

**(a)** 证明习题 22 的条件 $(\alpha)$、$(\beta)$ 和 $(\gamma)$ 得到满足（考察倍乘 $a_{\mathbf{M}}$，仿照习题 23 (a) 进行论证，并注意 $\operatorname{Ker}(a_{\mathbf{M}}^{r})$ 和 $\operatorname{Im}(a_{\mathbf{M}}^{r})$ 是 $\mathbf{M}$ 的子模）。

**(b)** 证明每个挠 A-模 M（习题 24 (c)）都是一个具有性质 P 的子模 $M_{a}$ 与一个子模 $M_{a}^{\prime}$ 的直和，其中倍乘 $M_{a}^{\prime}$ 在 $a_{M}$ 上的限制是双射（注意若 N 是挠 A-模且 $a_{N}$ 是单射，则 $a_{N}$ 是双射；为此将其化约到 N 单生成的情形，并使用习题 24 (a) 以及代数，第 VIII 章，第 2 节，第 2 节，引理 2）。

**(c)** 令 S 为 A 中满足其在环 A/a 中的典范像可逆的元素 $s \in A$ 的集合。证明 S 是 A 的乘性子集，且对于 A 的任意左理想 l，下列条件等价于：

$(\alpha) \mathfrak{l} \cap \mathbb{S} \neq \varnothing; (\beta) \mathfrak{l} + \mathfrak{a} = \mathbb{A}; (\gamma) (\mathbb{A} / \mathfrak{l})_{\mathfrak{a}} = 0$（使用 (b) 的记号）；(δ) 对所有 $x \in \mathbb{A}$，存在 $s \in \mathbb{S}$，使得 $sx \in \mathfrak{l}$。

推出 A 关于 S 有一个（左或右）分式环（第二章，第 2 节，习题 22），它是主理想环，且其唯一的非零双边理想由理想 $a^{n}$ 的典范像生成；此外，A 到此分式环的典范映射是单射。

**(d)** 现在假设双边理想 a 是极大的。证明对于每个整数 n > 0，环 $A/a^{n}$ 同构于完全准素环上的矩阵环 $\mathbf{M}_{r}(\mathbf{B}_{n})$（代数，第 VIII 章，第 6 节，习题 20）。若 $\mathfrak{b}_n$ 是 $\mathbf{B}_n$ 的极大理想，证明 $\mathfrak{b}_n^n = 0$，且 $\mathbf{B}_n$ 的每个（左或右）理想都形如 $\mathfrak{b}_n^k$，并且是单生成的。（一方面注意

$$
\mathbf {a} / \mathbf {a} ^ {n} = \mathbf {M} _ {r} (\mathfrak {b} _ {n})
$$

（代数，第 VIII 章，第 6 节，习题 5），另一方面，对 $k < n$，$\mathfrak{b}_n^k / \mathfrak{b}_n^{k+1}$ 必然是简单 $B_n$-模，否则 $\mathbf{M}_r(\mathfrak{b}_n^k)$ 不可能是单生成的 $(A / a^n)$-模。）

推出 $\hat{\mathbf{A}}$ 是 $\mathbf{A}$ 关于拓扑 $\mathcal{T}_{\mathbf{P}}(\mathbf{A}_s)$ 的完备化，即为矩阵环 $\mathbf{M}_r(\mathbf{B})$，其中 $\mathbf{B}$ 没有零因子，且其每个理想（左理想或右理想）都是同一个极大双边理想的幂。

## 解答

记 $T=a\cdot$。因 $ax=\sigma(x)a$，$T$ 是半线性的：其各次幂的核及像都是子模，且 $\mathfrak a^k M=T^k(M)$。

**(a)** 性质 $P$ 等价于每个元素被某次 $T$ 零化，因而对子模与有限直和封闭。若 $N\subseteq M$ 本质且有 $P$，对任一有限生成子模 $L$，交 $N\cap L$ 有限生成且本质。取 $r$ 使它被 $T^r$ 零化，同时令 $L$ 上的 $\ker T^r$ 已稳定（$L$ Noether）。这时 $\ker T^r\cap\operatorname{Im}T^r=0$，由本质性 $\operatorname{Im}T^r=0$。故 $L$ 被 $\mathfrak a^r$ 零化，从而 $M$ 有 $P$。

**(b)** 挠模的每个有限生成子模有有限长度，因为有限个循环挠模的直和满射到它，而循环挠模由第 24 题 (a) 有限长度。在这样一个 $L$ 上，稳定的核与像给出 Fitting 分解 $L=\ker T^r\oplus\operatorname{Im}T^r$：二者交为零，且 $T^rL=T^{2r}L$ 意味着任一 $x\in L$ 可减去一个 $T^r$ 的像使其被 $T^r$ 零化。第一项上 $T$ 幂零，第二项上 $T$ 双射。有限生成子模增大时，第一项自然包含于新的第一项，第二项也如此，因为它的元素在较大子模中属于每个 $\operatorname{Im}T^n$。取两类项的有向并，得到所求分解，其中 $M_{\mathfrak a}$ 恰为 $T$ 的局部幂零部分。

**(c)** 取 $\mathfrak a$ 为真非零理想，此时 $S$ 是不含零的乘性集。对非零左理想 $\mathfrak l$，$(\alpha)\Rightarrow(\beta)$ 因 $S$ 的元素模 $\mathfrak a$ 有左逆；$(\beta)\Rightarrow(\alpha)$ 则取 $\mathfrak l$ 中形如 $1-v$ 的元素，其中 $v\in\mathfrak a$。又 $(\beta)$ 等价于在有限长度模 $L=A/\mathfrak l$ 上有 $TL=L$，因为其生成元 $\bar1$ 属于 $\mathfrak a L$ 当且仅当 $\mathfrak l+\mathfrak a=A$。由 (b) 或有限长度的 Fitting 分解，这等价于 $L_{\mathfrak a}=0$。若有 $(\gamma)$，$T$ 在 $L$ 上单射，故在每个有限长度循环子模上也双射。对 $\bar x=x+\mathfrak l$ 取 $T$ 的原像在同一循环子模，得到 $\bar x=v\bar x$、$v\in\mathfrak a$；于是 $s=1-v\in S$ 且 $sx\in\mathfrak l$，即 $(\delta)$。最后 $(\delta)$ 对 $x=1$ 给出 $(\alpha)$。若 $\mathfrak l=0$ 且 $\mathfrak a$ 真，则 $(\gamma)$ 仍为真（$a$ 在正则模上单射），而其他条件为假，所以原文“任意左理想”需限于非零者。

对任一 $s\in S$，应用 $(\delta)$ 于 $As$，得关于 $S$ 的左 Ore 条件；对反环得右条件。因分母是非零因子，得到含 $A$ 的左右分式环 $R$，嵌入 $A$ 的分式除环。$R$ 的任一左理想由其在 $A$ 的收缩扩张而成：任一分式乘其左分母即给出该收缩中的元素。因此由 $A$ 的主理想性，$R$ 也是左主理想环；右侧同理。若允许 $\mathfrak a=A$，$S$ 在零商中会含零而不能得到所述单射局部化，故分式环断言也需要真理想条件。

设 $\mathfrak j$ 是 $R$ 的非零双边理想，其收缩 $I$ 非零。$A/I$ 有有限长度，按 (b) 分解。其中非 $\mathfrak a$-部分的每个元素，按上述对循环子模的论证，均被某个 $s=1-v\in S$ 零化，所以在 $R/\mathfrak j$ 的像为零。剩下的 $\mathfrak a$-部分被某个固定 $\mathfrak a^n$ 零化，故 $\mathfrak a^nR\subseteq\mathfrak j$。但一般这些非零双边理想并非都等于 $\mathfrak a$ 的幂。例如 $A=\mathbb Z$、$\mathfrak a=(6)$，在关于与 $6$ 互素的整数的局部化中，$(2)$ 不等于任何 $(6)^n$。当 $\mathfrak a$ 为极大双边理想时，以下 (d) 证明各 $A/\mathfrak a^n$ 中的双边理想为根的幂。$S$ 在每个 $A/\mathfrak a^n$ 中已经可逆（模幂零理想可提升单位），故 $R/\mathfrak a^nR\simeq A/\mathfrak a^n$，此时分类才恰为题述的幂。

**(d)** 置 $R_n=A/\mathfrak a^n$。由第 24 题 (a) 及其右侧版本，$R_n$ 在两侧均 Artin。其根是 $J=\mathfrak a/\mathfrak a^n$，因为这个理想幂零且其商为单 Artin 环 $R_1$。写 $R_1=M_r(D)$，其中 $D$ 为除环。在 $R_n$ 中提升该系统的矩阵单位，得到 $R_n=M_r(B_n)$，其中 $B_n$ 为相应角环，$\mathfrak b_n$ 为其根，$J=M_r(\mathfrak b_n)$ 且 $\mathfrak b_n^n=0$。

可使这些矩阵单位逐级相容。具体地，$R_{n+1}\to R_n$ 的核平方为零；一个幂等元的任意提升 $e$ 可用 $e-(2e-1)(e^2-e)$ 改成幂等元。依次在余下对角角环中提升，使对角幂等元互相正交且和为 $1$。再在对应角中提升第 $(i,1)$ 与 $(1,i)$ 矩阵单位为 $u_i,v_i$。$v_i u_i$ 模核为第一对角幂等元，所以在该角环中可逆；调整 $v_i$ 使该积恰为第一对角幂等元。$u_i v_i$ 是另一个角中幂等的提升，其补幂等元属于平方零核，故恰等于该角的单位。于是 $u_i v_j$ 为所需相容矩阵单位。

对 $0\le k<n$，$J^k/J^{k+1}\simeq R_1$ 为左 $R_1$ 模，由右乘 $a^k$ 给出（无零因子可消去 $a^k$）；作为右模同理由左乘得到。取相应的角行或角列，得 $\mathfrak b_n^k/\mathfrak b_n^{k+1}$ 在两侧皆为一维 $D$ 模，因为其 $r$ 份直和对应于 $R_1$ 的一行或一列。任一非零左理想 $L$ 取其中阶数最小的 $x\in\mathfrak b_n^k\setminus\mathfrak b_n^{k+1}$，则 $L\subseteq\mathfrak b_n^k$，而 $B_nx$ 已满射到该层。由 Nakayama，$B_nx=\mathfrak b_n^k=L$。右理想同理，包括零理想 $\mathfrak b_n^n$。

$A/\mathfrak l$ 是循环模，故有 $P$ 恰在某个 $\mathfrak a^n$ 包含于 $\mathfrak l$ 时成立。所以题定拓扑为 $\mathfrak a$-进，且 $\hat A=\varprojlim R_n=M_r(B)$，$B=\varprojlim B_n$。为看清角环的乘法，记 $\epsilon$ 为 $R_1$ 中第一对角幂等元；正则正规生成元 $a$ 给出
$$
\operatorname{gr}\hat A \simeq R_1[t;\bar\sigma],\qquad
t x=\bar\sigma(x)t .
$$
各分次项的识别来自上面的 $a^k$，且乘法由 $ax=\sigma(x)a$ 给出。若 $J_n^B=\ker(B\to B_n)$（$J_0^B=B$），则 $\operatorname{gr}B=\epsilon(\operatorname{gr}\hat A)\epsilon$，因为两边乘以提升的对角幂等元恰取出每级的角。次数 $n$ 的项为 $\epsilon R_1\bar\sigma^n(\epsilon)t^n$，在两侧都是一维 $D$ 空间。两个非零齐次项相乘时，系数是
$$
x\,\bar\sigma^i(y),\quad
x\in\epsilon R_1\bar\sigma^i(\epsilon),\quad
\bar\sigma^i(y)\in\bar\sigma^i(\epsilon)R_1\bar\sigma^{i+j}(\epsilon).
$$
把 $R_1$ 看成右 $D$ 向量空间的线性自同态环，此积是两个秩一子空间之间非零同构的复合，故非零。因而 $\operatorname{gr}B$ 无零因子，分离性给出 $B$ 无零因子。

最后取 $\pi\in J_1^B\setminus J_2^B$。任一阶数为 $k$ 的元素 $x$ 的非零初式，在左、右两侧乘法下都将每个分次项同构到移后 $k$ 次的项，因为这些项一维且乘积非零。对给定 $z\in J_k^B$，逐级用 $x$ 的左倍数消去其首项，所用系数阶数逐级增加，故可在完备 $B$ 中相加，得到 $J_k^B=Bx$；右侧同样 $J_k^B=xB$。取 $x=\pi^k$ 得 $J_k^B=(J_1^B)^k$。任一非零单侧理想取其中最小阶元素，即等于相应 $J_k^B$，而零理想是这些幂的交。$J_1^B$ 为唯一的极大双边理想，因为 $B/J_1^B=D$ 且其余类非零的元素由上述 $k=0$ 的等式在两侧可逆。

---
