## 题面

**第 28 题** ¶

若有限生成 A-模 E 的每个子模在 E 中都有一个其元素都是强准素的准素分解（习题 27），则称 E 为强 Lasker 模。

**(a)** 证明：要使有限生成 A-模 E 是强 Lasker 模，必须且只需它满足习题 23 的公理 (LA $_{II}$ ) 及下面的公理：

$(\mathbf{L}\mathbf{A}_{\mathrm{III}})$ 对理想的每个序列 $(\mathfrak{b}_k)$ （A 中的）及 E 的每个子模 F，子模的递增序列 $\mathbf{F}:(\mathfrak{b}_1\mathfrak{b}_2\dots \mathfrak{b}_k)$ 是平稳的。

（为证条件必要，用习题 27 (d)。为证条件充分，先证明 $(\mathrm{LA}_{\mathrm{III}})$ 蕴涵 $(\mathrm{LA}_{\mathrm{I}})$ ，再利用习题 27 (a) 证明它蕴涵每个准素理想的指数都有限。）

**(b)** 证明习题 23 (c) 中定义的环 A 满足 $(\mathbf{LA}_{\mathrm{III}})$ 。

**(c)** 设 $\mathbf{K}$ 是域，$\mathbf{V}$ 是无穷维 $\mathbf{K}$ -向量空间，$\mathbf{A} = \mathbf{K} \oplus \mathbf{V}$ 是一个环，其乘法由下式定义

$$
(a, x) (a ^ {\prime}, x ^ {\prime}) = (a a ^ {\prime}, a x ^ {\prime} + a ^ {\prime} x).
$$

证明在 A 中每个理想 $\neq A$ 都是强准素的，尽管 A 不是 Noether 环。

**(d)** 设 E 是有限生成 A-模，$E' \subset E$ 是有限生成子模。要使 E 是强 Lasker 模，必须且只需 $E'$ 与 $E/E'$ 都是强 Lasker 模。特别地，若 A 是强 Lasker 环，则每个有限生成 A-模都是强 Lasker 模。若 E 是强 Lasker A-模，则对 A 的每个乘性子集 S，$S^{-1}E$ 是强 Lasker $S^{-1}A$ -模。

**(e)** 把习题 3 与 4 推广到强 Lasker 模。

## 解答

**(a)** 若 $E$ 强 Lasker，第二公理由第 23 题。对 $F$ 取有限个强准素分量，逐个对分量以 $\mathfrak b_1,\mathfrak b_2,\ldots$ 取冒号。按第 27 题 (d)，每次严格变大或直接变成全体，或仍准素但指数严格减小，故每个分量只变有限次。冒号与交交换，所以给出第三公理。

反过来，第三公理保证对任一 $S$，$\operatorname{sat}_S(F)$ 由一个 $F:(s)$ 达到，$s\in S$。否则每次可选当前冒号外的饱和元，再选一个消去它的 $S$ 元乘到当前分母上，得到严格增加的乘积冒号列，违反第三公理。故第一公理成立，与第二公理合用得 Lasker 性。

若有无穷指数的 $\mathfrak p$-准素子模 $Q$，可总能通过取一个理想的冒号使其严格变大而仍为无穷指数的 $\mathfrak p$-准素子模。若 $Q:\mathfrak p$ 严格变大，用它即可：若其为全体或有限指数，就会给 $Q$ 一个有限指数。若 $Q:\mathfrak p=Q$，用第 27 题 (a) 的某个 $(\alpha)$。不断迭代得到第三公理所禁止的乘积冒号列。因此所有准素子模都是强准素。

**(b)** 原结论不成立。对第 23 题 (c) 的环，令
$$
\mathfrak a=\bigoplus_{i\ge1}X_i^iK[[X_i]]
$$
为孤立坐标理想的直和，令每个 $\mathfrak b_k=\mathfrak n=\bigoplus_i X_i K[[X_i]]$。则 $\mathfrak n^k=\bigoplus_i X_i^k K[[X_i]]$。孤立坐标 $X_{k+2}$ 不在 $\mathfrak a:\mathfrak n^k$ 中（与 $X_{k+2}^k$ 的积阶数仅 $k+1$），却在 $\mathfrak a:\mathfrak n^{k+1}$ 中。故冒号列严格递增，违反第三公理。

**(c)** 在方零环中，非零标量部分的元素都是单位，所有真理想包含于唯一极大理想 $V$，且 $V^2=0$。故任一真理想都为 $V$-准素，指数至多 $2$。另一方面 $V$ 的模结构经 $K$，无穷维使该理想非有限生成，故环非 Noether。

**(d)** 限制、取商或局部化有限强准素分解，指数上界均保留；与第 23 题 (e) 同样给出向子模、商与局部化的继承性。反过来，先由第 23 题 (e) 得 $E$ Lasker。对任一商 $L=E/F$，它有子模 $U=(E'+F)/F$、商 $V=E/(E'+F)$，均由继承性强 Lasker。设 $I_n=\mathfrak b_1\cdots\mathfrak b_n$。在 $V$ 上零化子 $0:_V I_n$ 从 $n_0$ 起稳定。对任何 $x\in 0:_L I_n$、$n\ge n_0$，得 $I_{n_0}x\subseteq U$。该子模还被尾部乘积 $\mathfrak b_{n_0+1}\cdots\mathfrak b_n$ 消去。第三公理在 $U$ 上给这些尾部乘积的零化子从某个 $N$ 起稳定，所以当 $n\ge N$，已有 $I_Nx=0$。这就是 $E$ 的第三公理，故由 (a) 强 Lasker。有限直和与商给出环的结论。

**(e)** 在强 Lasker 模中，任一准素子模的弱伴随集合单点，故把它的强准素分解化既约后只有一个分量，它本身便是强准素。于是第 3 题对非空族的证明不变：共同幂和补集乘法单射给准素交，反向用准素分量的有限指数，且指数为上确界。

第 4 题处处以弱伴随素代替伴随素，令 $R_n$ 为 $\mathfrak p^n E$ 关于 $\mathfrak p$ 的饱和。$E_\mathfrak p/\mathfrak p^n E_\mathfrak p\ne0$ 仍由有限生成及 Nakayama 给出，故 $R_n$ 准素；它包含于每个具有给定指数上界的分量。是否合格仍恰由 $\mathfrak p\notin\operatorname{Ass}_f(R_n)$ 判断，其余根由弱伴随的短正合包含自动出现。因此同一最小阈值给出 $Q(\mathfrak p,n)$ 与典范分解，既约性由第 20 题判断。有限生成仍给 $\operatorname{Supp}(E/\mathfrak p^nE)=V(\mathfrak p)$；弱伴随素及上述饱和均与局部化相容，故 (d) 的分解、拉回与最小阈值也照样成立。

---
