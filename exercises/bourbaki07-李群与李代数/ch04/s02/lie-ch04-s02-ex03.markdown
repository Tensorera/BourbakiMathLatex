## 题面

**第 3 题**

设 G 是一个群，B 是 G 的一个子群，$(\mathrm{C}(w))_{w\in\mathbb{W}}$ 是 G 关于 B 的双陪集族。若存在 W 的一个子集 S，使以下条件得到满足，则称 B 为 G 的 Tits 子群：

**(1)** $C(s)$（其中 $s \in S$）的并集生成 $G$；

**(2)** 对所有 $s \in S$，集合 $B \cup C(s)$ 是 $G$ 的子群，且 $B$ 在 $B \cup C(s)$ 中的指数为 $\geqslant 3$；

**(3)** 对所有 $s \in S$ 和所有 $w \in W$，存在元素 $w' \in W$，使得 $C(s).C(w) \subset C(w) \cup C(w')$。

从现在起，假设 B 是 G 的 Tits 子群，并给定 W 的一个满足条件 (1)、(2) 和 (3) 的子集 S。

**a)** 证明 $C(s)^{-1} = C(s)$ 以及 $C(s).C(s) = B \cup C(s)$ 对所有 $s \in S$ 成立。证明对所有 $s \in S$ 和所有 $w \in W$，存在元素 $w'' \in W$，使得 $C(w).C(s) \subset C(w) \cup C(w'')$。

**b)** 若 $w \in \mathbf{W}$，则 $w$ 的长度（记为 $l(w)$）是最小的整数 $n \geqslant 0$，使得存在 $s_1, \ldots, s_n \in \mathbf{S}$ 满足 $\mathrm{C}(w) \subset \mathrm{C}(s_1) \ldots \mathrm{C}(s_n)$。证明 $l(w)$ 对所有 $w \in \mathbf{W}$ 都是有限的。

设 $u, v \in W$ 满足 $l(u) < l(v)$，并令 $s \in S$。证明：若 $C(v) \subset C(u).C(s)$（分别，$C(v) \subset C(s).C(u)$），则 $C(v) = C(u).C(s)$（分别，$C(v) = C(s).C(u)$）（按 $u$ 的长度作归纳。若 $C(v) \neq C(u).C(s)$，则 $C(u).C(s) = C(u) \cup C(v)$。利用归纳假设，证明存在 $t \in S$ 和 $w \in W$，使得

$$
\mathrm{C} (u) = \mathrm{C} (t). \mathrm{C} (w) \quad \text { with } \quad l (w) = l (u) - 1.
$$

由关系 $\mathrm{C}(v) \subset \mathrm{C}(u).\mathrm{C}(s) = \mathrm{C}(t).\mathrm{C}(w).\mathrm{C}(s)$ 以及 $\mathrm{C}(t).\mathrm{C}(w) = \mathrm{C}(u) \neq \mathrm{C}(v)$，推出存在元素 $w' \neq w$，使得

$C(w') \subset C(w).C(s)$ 且 $C(v) \subset C(t).C(w')$，从而 $l(w') \geqslant l(v) - 1 > l(u) - 1 = l(w)$。归纳假设现在推出

$$
\mathrm{C} (w ^ {\prime}) = \mathrm{C} (w). \mathrm{C} (s).
$$

此外，

$$
\begin{array}{c} \mathrm{C} (t). \mathrm{C} (u). \mathrm{C} (s) = \mathrm{C} (t). \mathrm{C} (t). \mathrm{C} (w). \mathrm{C} (s) = \mathrm{C} (t). \mathrm{C} (w). \mathrm{C} (s) \cup \mathrm{C} (w). \mathrm{C} (s) \\ = \mathrm{C} (u). \mathrm{C} (s) \cup \mathrm{C} (w ^ {\prime}) = \mathrm{C} (u) \cup \mathrm{C} (v) \cup \mathrm{C} (w ^ {\prime}) \end{array}
$$

又有

$$
\mathrm{C} (t). \mathrm{C} (u). \mathrm{C} (s) = \mathrm{C} (t). (\mathrm{C} (u) \cup \mathrm{C} (v)) \supset \mathrm{C} (t). \mathrm{C} (t). \mathrm{C} (w) \supset \mathrm{C} (w),
$$

由于 $w \neq u, v, w'$，这就矛盾了。

**c)** 证明：对所有 $w \in \mathbf{W}$ 和所有 $s \in S$，存在唯一元素，记为 $s.w$（分别为 $w * s$），异于 $w$，并满足

$$
\begin{array}{c} \mathrm{C} (s. w) \subset \mathrm{C} (s). \mathrm{C} (w) \subset \mathrm{C} (w) \cup \mathrm{C} (s. w) \\ (\text {resp.} \mathrm{C} (w * s) \subset \mathrm{C} (w). \mathrm{C} (s) \subset \mathrm{C} (w) \cup \mathrm{C} (w * s)). \end{array}
$$

（按 $l(w)$ 归纳证明 $C(s).C(w) \neq C(w)$。为此，写成

$$
\mathrm{C} (w) = \mathrm{C} (u). \mathrm{C} (t)
$$

其中 $t \in S$、$u \in W$，且 $l(w) = l(u) + 1$。若 $C(s).C(w) = C(w)$，则

$$
\mathrm{C} (s). \mathrm{C} (u). \mathrm{C} (t) = \mathrm{C} (u). \mathrm{C} (t)
$$

在右边乘以 $\mathrm{C}(t)$，得到 $\mathrm{C}(u) \cup \mathrm{C}(w) = \mathrm{C}(s).\mathrm{C}(u) \cup \mathrm{C}(w)$。由于归纳假设给出 $\mathrm{C}(u) \neq \mathrm{C}(s).\mathrm{C}(u)$，由 b) 得

$$
\mathrm{C} (s). \mathrm{C} (u) = \mathrm{C} (w),
$$

从而

$$
\mathrm{C} (u) \subset \mathrm{C} (s). \mathrm{C} (s). \mathrm{C} (u) = \mathrm{C} (s). \mathrm{C} (w) = \mathrm{C} (w),
$$

这是荒谬的）。

**d)** 设 $s \in S$。证明映射 $p_s: w \mapsto s.w$（分别为 $q_s: w \mapsto w * s$）是 $W$ 的一个置换，并且 $p_s^2 = \operatorname{Id}(\operatorname{resp.} q_s^2 = \operatorname{Id})$。证明 $p_s \circ q_t = q_t \circ p_s$ 对所有 $s, t \in S$ 成立（研究 $C(s).C(w).C(t)$（其中 $w \in W$）的乘积，并证明 $(s.w) * t \in \{w, s.w, w * t, s.(w * t)\}$；证明 $(s.w) * t \notin \{s.w, w * t\}$，并证明若 $(s.w) * t = w$，则 $s.w = w * t$ 且 $w = s.(w * t)$）。

**e)** 证明由 $p_{s}$（分别为 $q_{s}$）在 $s \in S$ 中生成的置换群 P（分别为 Q）在 W 上单纯传递地作用（为证明 P 是传递的，使用 (2) 并按第 1 项引理 1 的方法论证；为证明 P 是单纯传递的，使用 d)）。推出 W 有唯一的群结构，使得映射 $p \mapsto p(e)$

（其中 $e$ 表示 $W$ 中满足 $B = C(e)$ 的元素）是从 $P$ 到 $W$ 的同构。映射 $q \mapsto q(e)$ 于是也是同构；此外，$s.w = w * s = sw$ 对所有 $s \in S$ 和所有 $w \in W$ 成立，且 $C(w)^{-1} = C(w^{-1})$。

**f)** 证明对 $(W,S)$ 是一个 Coxeter 系统，并推广第 4 项的结果。

**g)** 设 X 是 S 的一个子集，$W_{X}$ 是由 X 生成的 W 的子群。证明并集 $G_{X}$，它由 $C(w)$（其中 $w \in W_{X}$）组成，是 G 的子群，并且第 5 项定理 3 仍然成立。证明 B 是 $G_{X}$ 的 Tits 子群。推广第 5 项命题 2 和 3，以及第 6 项定义 2、命题 4 和定理 4。证明 S 正是 $w \in W$ 中满足 $B \cup C(w)$ 是异于 B 的 G 的子群的那些元素的集合。因此，Coxeter 系统 (W, S) 和群 W（称为 (G, B) 的 Weyl 群）只依赖于 (G, B)。

**h)** 设 N 是 G 的一个子群，满足 $B \cap N$ 在 N 中正规，并且每个关于 B 的双陪集 $C(w)$ 与 N 的交是关于 $B \cap N$ 的一个双陪集。证明群 $N/(B \cap N)$ 可以认作 W，并且 $(G, B, N, S)$ 是一个 Tits 系统。

## 解答

以 $e$ 标记 $B$，并缩写 $C_w=C(w)$。这里默认 $S$ 由非恒等双陪集组成，这也由 (2) 推出。

**a)** $H_s=B\cup C_s$ 是子群，故其补集 $C_s$ 在取逆下不变。$B\subset C_s^2$。此外任选两个不同的基点外左陪集 $xB,yB\in H_s/B$，其中 $x,y\in C_s$，则 $x^{-1}y\in H_s\setminus B=C_s$，所以 $C_s^2$ 与 $C_s$ 相交。积为双陪集的并，故 $C_s^2=H_s$。取逆将 (3) 变为相应的右积条件。

**b)** 生成条件与 a) 保证每个群元素是有限个 $C_s$ 的积，故每个长度有限。对 $\ell(u)$ 同时证明左、右说法，取逆互换。若 $\ell(u)=0$，右积仅一类，显然。否则由最短词的首字及归纳，写 $C_u=C_tC_w$，$\ell(w)=\ell(u)-1$：首字之外所选双陪集必须有这个长度，而且把 $C_w$ 左乘 $C_t$ 时长度升高，故由归纳为单一类。若本题右积不是单一类，便为 $C_u\cup C_v$。在 $C_tC_w C_s$ 中产生 $C_v$ 的中间类须为 $w'\ne w$，故 $\ell(w')\ge\ell(v)-1>\ell(w)$，从而归纳给 $C_wC_s=C_{w'}$。于是
$$
C_t C_u C_s=(B\cup C_t)C_w C_s=C_{w'}\cup C_u\cup C_v .
$$
另一方面 $C_u\subset C_u C_s$，故左边包含 $C_t C_u=C_t^2C_w\supset C_w$，矛盾。

**c)** 对长度归纳证明 $C_s C_w\ne C_w$。基例显然。写 $C_w=C_u C_t$，$\ell(w)=\ell(u)+1$，由 b) 可得这样的最短后缀分解。假若相等，右乘 $C_t$ 并用 a)，得 $C_s C_u\cup C_w=C_u\cup C_w$。归纳排除 $C_sC_u=C_u$，于是必含 $C_w$，因 b) 它等于 $C_w$。再左乘 $C_s$ 则左边包含 $C_u$ 而右边为 $C_w$，矛盾。唯一的另一类就是 $p_s(w)$；取逆得 $q_s(w)$。

**d)** 由 $C_s^2=B\cup C_s$ 可知左乘 $H_s$ 的轨道标签恰为 $\{w,p_s(w)\}$；对每个该集合中的元素再左乘 $H_s$ 得到同一集合（亦可直接展开 $C_s^2 C_w$）。故 $p_s$ 为无固定点对合，$q_t$ 同理。左右乘 $H_s,H_t$ 交换，故得到同一个标签集
$$
\{w,p_s w,q_t w,q_t p_s w\}=\{w,p_s w,q_t w,p_s q_t w\}.
$$
$q_tp_s w$ 既非 $p_sw$，也非 $q_tw$，由 $q_t$ 无固定点及单射性。若它等于 $w$，则 $p_sw=q_tw$，从而 $p_sq_tw=w$。若不等于 $w$，只能等于 $p_sq_tw$。故两置换交换。

**e)** 最短词的首字分解表明每个非基点是某个 $p_s$ 作用在短一阶的标签上，因此 $P$ 传递，$Q$ 同理。若 $p\in P$ 固定 $e$，它与传递群 $Q$ 交换，遂固定所有点，故作用单纯传递。通过 $p\mapsto p(e)$ 搬运群律到 $W$，该群律唯一。此时 $p_s(w)=sw$，每个 $q$ 与全部左平移交换，故为右乘 $q(e)$；特别 $q_s(w)=ws$。按通常的函数复合次序，$q\mapsto q(e)$ 是反同构（或取 $q(e)^{-1}$ 得同构），原题把左右乘积写成相同次序亦须相应更正。按 b) 在各步采用最短乘积，再取逆，可知逆双陪集标签为 $w^{-1}$。

**f)** 定义 $P_s=\{w:C_sC_w=C_{sw}\}$。$e\in P_s$，且 $C_s^2=B\cup C_s$ 说明两点 $w,sw$ 中恰有一个属于 $P_s$。若 $w\in P_s$ 而 $wt\notin P_s$，利用 $C_sC_w C_t=C_{sw}C_t$。右边只含标签 $swt,sw$，但先展开 $C_w C_t$ 时其中含 $wt$，再左乘 $C_s$ 时仍含 $wt$（因 $wt\notin P_s$）。所以 $wt=sw$，因为 $swt\ne wt$。§1 命题 6 给出 Coxeter 公理，并识别 $P_s$ 为左乘使长度增加的标签。任一约化乘积因而给精确的双陪集乘法，各个非约化乘积只含依次选择保留或略去字母得到的标签。若 $w=u s v$ 长度可加，则
$$
C_w C_{w^{-1}}=C_u C_s C_v C_{v^{-1}} C_s C_{u^{-1}}
\supset C_u C_s C_{u^{-1}}\supset C_{usu^{-1}}.
$$
对约化词的每个位置使用此式，归纳得由 $C_w C_{w^{-1}}$ 生成的子群包含全部该词字母的双陪集，因而包含 $C_w$。对于非恒等 $w$，$B\subset C_w C_{w^{-1}}$，该子群也恰由 $C_w$ 生成（逆积自然在后者里）。这给出第 4 项定理及推论。

**g)** 上述乘积规则和取逆证明 $G_X$ 是由 $B$ 及 $C_s$（$s\in X$）生成的子群。其双陪集与标签正是 $W_X$。若 $X\ne\varnothing$，任一 $C_s^2$ 已包含 $B$，三条 Tits 子群性质限制后保持。若 $X=\varnothing$，得到秩零系统 $G_X=B$；条件 (1) 须理解为由 $B$ 连同简单双陪集生成，否则空族只生成平凡群。任一包含 $B$ 的子群 $H$ 为双陪集之并。若 $C_w\subset H$，f) 表明 $w$ 的每个约化字母 $s$ 都满足 $C_s\subset H$。因此 $H=G_X$，$X=\{s:C_s\subset H\}$ 唯一；由支集性质同时得到包含与任意交的对应。特别 $B\cup C_w$ 为真大于 $B$ 的子群当且仅当 $w$ 是简单生成元。

对 $g\in C_w$，逐步用乘积规则，得到
$$
G_X g G_Y=\bigcup_{v\in W_XwW_Y}C_v.
$$
一方面所有乘积只落在该标签集；另一方面 $C_x C_w C_y$ 至少包含 $C_{xwy}$，由约化词和每步允许乘上简单生成元得到。若 $gBg^{-1}\subset G_X$，则 $C_w C_{w^{-1}}\subset G_X$，由 f) 得 $C_w\subset G_X$，故 $g\in G_X$。定义抛物子群为含某个 $B$ 的共轭子群。刚证的分类说明抛物子群是 $G_X$ 的共轭，且在一个抛物子群内的 $B$ 的两个共轭由其中元素比较。具体说，若 $gG_Xg^{-1}=G_Y$，则 $gBg^{-1}\subset G_Y$，故 $g\in G_Y$ 且 $X=Y$。若两个抛物子群之交抛物，将其同时共轭为含 $B$ 的群；$gP_1g^{-1}\subset P_2$ 时有 $gBg^{-1}\subset P_2$，得 $g\in P_2$、$P_1\subset P_2$。若 $Q_1,Q_2$ 在子群 $Q$ 中，只须把 $Q_1$ 所含的某个 $B$ 共轭与 $Q$ 一起移回 $B$，同理知把 $Q_1$ 共轭到 $Q_2$ 的元在 $Q$。特别抛物子群自正规化。这推广了各所列断言。

**h)** 双陪集的交条件给出标签与 $N/(B\cap N)$ 的双射。简单标签 $s$ 的代表在 $N$ 的商中具有阶二，因为 $C_s^{-1}=C_s$，且不在 $B$。取 $n_s,n_w\in N$ 为两标签的代表，$n_sn_w$ 不可能仍标为 $w$，否则在 $N/(B\cap N)$ 中 $s=1$；故它标为 $sw$。于是此双射保持生成元左乘，是群同构。$G$ 由 $B,N$ 生成，因为每个双陪集均遇到 $N$；(T3) 即 c)，厚性 (2) 给 (T4)，与习题 1 的末段相同。

---
