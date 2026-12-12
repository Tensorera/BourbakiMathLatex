## 题面

¶ a) 设 S 是拓扑群 G 的一个稳定子集。试证 $\mathring{S}$ 与 $\overline{S}$ 都是稳定的，且 $SS\subset\mathring{S}$ 与 $\mathring{SS}\subset\mathring{S}$ 。若此外 S 是开的且 $e\in\overline{S}$ ，则 $S=\mathring{\overline{S}}$ （若 $x\in\overline{S}-S$ ，试证 $x$ 是 S 的一个边缘点）。

b) 在本题的其余部分，G 是一个交换拓扑群，写成加法。对 G 的每个非空子集 A ，用 $s(A)$ 表示所有 $x \in G$ （满足 $x + A \subset A$ 者）组成的集合，即诸集合 A - y （y 取遍 A）的交；设 $b(A) = s(A) \cap s(-A)$ 。集合 $s(A)$ 是 G 的一个稳定子集，而 $b(A)$ 是 G 的一个子群，由所有 $x \in G$ （满足 $x + A = A$ 者）组成。试证：若 F 是 G 的任一非空闭子集，则 $s(F)$ 是闭的。对 G 的每个非空子集 A ，我们有 $s(A) \subset s(\overline{A})$ 与 $s(A) \subset s(\mathring{A})$ ；而若 $A = \mathring{\overline{A}}$ ，则 $s(\mathring{\overline{A}}) = s(\overline{\overline{A}})$ 。

c) 设 $\mathfrak{S}$ 是所有稳定开子集 $S$ （$G$ 的，满足 $0 \notin S$ 者）组成的集合，并设 $\mathfrak{S} \neq \emptyset$ 。则集合 $\mathfrak{S}$ （按包含关系排序）是归纳的；设 $\mathfrak{M} \neq \emptyset$ 是其极大元组成的集合。试证：若 $\mathbf{M} \in \mathfrak{M}$ ，则 $\mathbf{M} = \overline{\mathbf{M}}$ [利用 $a$ ]，且对每个整数 $n > 0$ ，$\mathbf{M}$ 等于所有 $x \in \mathbf{G}$ （满足 $nx \in \mathbf{M}$ 者）组成的集合。此外，子群 $b(\mathbf{M})$ 等于 $\mathbf{M} \cup (-\mathbf{M})$ 在 $\mathbf{G}$ 中的余集（若 $x \notin \mathbf{M}$ 且 $-x \notin \mathbf{M}$ ，考虑诸集合 $kx + \mathbf{M}$ （整数 $k \geqslant 0$ ）的并）；推出 $\mathbf{G} = \mathbf{M} - \mathbf{M}$ 。

一个闭子群 $\mathbf{B}$ （$\mathbf{G}$ 的）称为剩余的，如果存在 $\mathbf{M} \in \mathfrak{M}$ 使得 $\mathbf{B} = b(\mathbf{M})$ 。

d) G 的所有剩余子群的交称为 G 的根，记作 $T_{G}$ 。若 $T_{G}=G$ （相应地，$T_{G}=\{0\}$ ），则称 G 是一个根群（相应地，无根群）。x 属于 $T_{G}$ ，当且仅当 G 的每个包含 x 的稳定开子集也包含 0。由此推出：若 G 是离散的，则 $T_{G}$ 是 G 的挠子群。若 f 是 G 到交换拓扑群 $G'$ 中的任一连续同态，则 $f(T_{G})\subset T_{G'}$ 。若 H 是 G 的一个含于 $T_{G}$ 的子群，则 $T_{G/H}=T_{G}/H$ 。子群 $T_{G}$ 是 G 的子群 H （使 G/H 无根者）中最小的一个。

e) 试证：在 G 的满足 $T_{H} = H$ 的诸子群 H 中，有一个最大的 $H_{0} \subset T_{G}$ ，它是闭的。

$f)$ 若 $\mathbf{T}_{\mathbf{G}} \neq \mathbf{G}$ ，则 $\mathbf{T}_{\mathbf{G}}$ 是开的，当且仅当 $\mathbf{G}$ 中存在一个剩余的开子群[试证：若 $b(\mathbf{M})$ 对某个 $\mathbf{M} \in \mathfrak{M}$ 是开的，则 $\mathbf{T}_{\mathbf{G}} \supset b(\mathbf{M})$ （利用 $e)$ ）]。

## 解答

**a)** 稳定指乘积封闭。英文原版两个混合乘积的准确记号是 $SS^\circ\subset S^\circ$ 与 $S^\circ S\subset S^\circ$。固定一个 $s\in S$，$sS^\circ$ 与 $S^\circ s$ 都是落在 $S$ 内的开集，因而落在 $S^\circ$ 中。这也说明 $S^\circ$ 稳定。若 $x,y\in\overline S$，由乘法连续，$xy\in\overline{SS}\subset\overline S$，故闭包稳定。按题面不带内点符号的 $SS\subset S^\circ$ 是假的，例如加法群 $\mathbb R$ 中的 $S=[0,\infty)$。另一个字面包含 $(SS)^\circ\subset S^\circ$ 则直接由 $SS\subset S$ 得出。

若 $S$ 开且 $e\in\overline S$，取 $x\in(\overline S)^\circ$。此内点邻域与开集 $xS^{-1}$ 相交，因为 $x\in\overline{xS^{-1}}$。交为非空开集且包含于 $\overline S$，故遇到 $S$。于是有 $t,s\in S$ 使 $t=xs^{-1}$，即 $x=ts\in S$。反包含因 $S$ 开而成立。

**b)** 两个把 $A$ 平移进自身的元素之和仍有此性质，故 $s(A)$ 稳定。又 $s(-A)=-s(A)$，所以 $b(A)$ 正是平移后等于 $A$ 的元素，构成子群。闭集 $F$ 的 $s(F)=\bigcap_{y\in F}(F-y)$ 闭。若 $x+A\subset A$，平移同胚保持闭包与内点，故 $x+\overline A\subset\overline A$ 且 $x+A^\circ\subset A^\circ$。如内点为空，相应稳定子可自然取为全群。若 $A=(\overline A)^\circ$，则稳定 $\overline A$ 的平移还稳定 $A$，故 $s((\overline A)^\circ)=s(\overline A)$。

**c)** 需要存在一个**非空**的开稳定集避开 $0$，否则只含空集的情况不能推出 $G=M-M$。链的并仍开、稳定且避开 $0$，故 Zorn 引理给出极大元 $M$，且在该假设下每个极大元非空。由 a)，$(\overline M)^\circ$ 开稳定并含 $M$。若它含 $0$，可取对称开邻域 $U\subset\overline M$；$U$ 中 $M$ 和 $-M$ 都稠密且相对开，因此必相遇。这会使 $0\in M$，矛盾。由极大性，
$$
M=(\overline M)^\circ.
$$
这就是英文原版中上划线与内点符号叠用的公式，题面 $M=\overline M$ 则并不成立（如 $\mathbb R$ 中的极大元 $(0,\infty)$）。对 $n>0$，$\{x:nx\in M\}$ 开稳定、避开 $0$ 且含 $M$，故等于 $M$。

若 $x,-x\notin M$，则 $\bigcup_{k\ge0}(kx+M)$ 开稳定且不含 $0$，因为 $-kx\in M$ 会迫使 $-x\in M$。由极大性它等于 $M$，得 $x+M\subset M$；同理 $-x+M\subset M$，所以 $x\in b(M)$。反过来，$x\in M$ 且 $x+M=M$ 会使 $x=x+m$ 对某个 $m\in M$ 成立，迫使 $0\in M$；对 $-M$ 同理。因此 $b(M)=G\setminus(M\cup(-M))$，特别闭。固定 $m\in M$，任一 $x\in M\cup b(M)$ 可写作 $(x+m)-m$。对 $x\in -M$ 用负号交换两个差项，便知 $G=M-M$。

**d)** 极大开稳定集的族对取负封闭。由 c)，$x\in T_G$ 当且仅当它不属于任何这样的极大元。任意非空开稳定集避开 $0$ 时可扩充到极大元，故等价于题中的判据；若没有这种非空集，空交约定为 $G$，判据也成立。离散群中，挠元的正整数倍列含 $0$，所以位于根；非挠元 $x$ 的正倍集合是一个开稳定集，含 $x$ 却不含 $0$，故不在根。对连续同态 $f$，拉回开稳定集仍开稳定，从而 $f(T_G)\subset T_{G'}$。

若 $H\subset T_G$，商映射已给出 $T_G/H\subset T_{G/H}$。若 $x\notin T_G$，取一个含 $x$ 的极大开稳定集 $M$，则 $H\subset b(M)$，故 $M$ 对 $H$ 饱和。其商像开稳定、含 $x+H$、避开零陪集，所以 $x+H\notin T_{G/H}$。得等号。取 $H=T_G$ 即得无根商；对任何无根商，函子性迫使其核包含 $T_G$，故它最小。

**e)** 各满足 $T_H=H$ 的子群的和仍满足此条件：每个原子群到这个和的包含连续，由 d) 的函子性，它们都落在这个和的根中，因而生成全和。这样得最大子群 $H_0$，且由包含 $H_0\to G$ 知 $H_0\subset T_G$。它的闭包也满足此条件：若闭包有非空开稳定集避开 $0$，它与稠密子群 $H_0$ 的交就是在 $H_0$ 中的同类非空集，矛盾。由最大性 $H_0$ 闭。

**f)** 若某个剩余子群 $B=b(M)$ 开，则 $B$ 是根群。否则取 $B$ 中的非空开稳定集 $S$ 避开 $0$；因 $B$ 开，$S$ 在 $G$ 中也开。由 $B$ 中每个元都保持 $M$，$S\cup M$ 仍为开稳定集且避开 $0$，又因 $B\cap M=\varnothing$ 而严格包含 $M$，矛盾。于是 e) 给出 $B\subset T_G$，反包含由定义成立，故 $T_G=B$ 开。反过来，若 $T_G$ 开且不同于 $G$，由 d) 存在至少一个剩余子群；任一个包含这个开子群 $T_G$，所以为开。

---
