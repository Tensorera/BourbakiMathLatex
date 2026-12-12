## 题面

**第 22 题** ¶

设 A 是一个环（不必交换），S 是 A 的一个乘性子集。

**(a)** 设 $\mathcal{F}$ 是由左理想 $\mathfrak{l}$ （ $\mathbf{A}$ 中满足如下条件的：对所有 $a\in \mathbf{A}$ ，存在 $s\in \mathbf{S}$ 使 $sa\in \mathfrak{l}$ ）组成的集合；这特别蕴含 $\mathfrak{l}\cap \mathbf{S}\neq \varnothing$ 。证明 $\mathcal{F}$ 是拓扑化的且幂等的。

**(b)** 设 B 是一个环，$\phi: A \to B$ 是一个环同态。若序偶 $(B, \phi)$ 满足下列条件，则称之为 $A$ 的分母在 $S$ 中的左分式环：

**(I)** 若 $\phi(a) = 0$ ，则存在 $s \in S$ 使 $sa = 0$ 。

**(II)** 若 $s \in S$ ，则 $\phi(s)$ 在 $B$ 中可逆。

**(III)** B 的每个元素都形如 $(\phi(s))^{-1}\phi(a)$ ，其中 $a \in \mathbf{A}$ 。

证明下列性质等价：

(α) 环 A 有一个分母在 S 中的左分式环。

(β) 下列条件成立：

$(\beta_{1})$ 对所有 $s \in S$ ，$a \in A$ ，存在 $t \in S$ 与 $b \in A$ 使 $ta = bs$ 。

$(\beta_{2})$ 若 $a \in \mathbf{A}$ 与 $s \in \mathbf{S}$ 满足 $as = 0$ ，则存在 $t \in \mathbf{S}$ 使 $ta = 0$ 。

(γ) S 的诸元素在 $A_{F}$ 中的典范像是可逆的。

此外这些性质蕴含下列性质：

(δ) 主理想 As（其中 $s \in S$ ）属于 F，并且每个理想 $m \in F$ 都包含这些主理想之一。

(ε) 每个 $s \in S$ 的左零化子含于 $\mathcal{FA}_{s}$ 。

(ζ) 对 A-模的每个正合列 $0 \to \mathbf{M} \xrightarrow{h} \mathbf{N} \xrightarrow{p} \mathbf{P} \to 0$ ，序列 $0 \longrightarrow \mathbf{M}_{\mathcal{F}} \xrightarrow{h_{\mathcal{F}}} \mathbf{N}_{\mathcal{F}} \xrightarrow{p_{\mathcal{F}}} \mathbf{P}_{\mathcal{F}} \longrightarrow 0$ 是正合的。

（证明 $(\alpha) \Rightarrow (\beta) \Rightarrow (\gamma) \Rightarrow (\alpha)$ 。为看出 $(\gamma)$ 蕴含 $(\alpha)$ ，注意对每个 A-模 M 及每个 $x \in \mathcal{FM}$ ，存在 $s \in S$ 使 $sx = 0$ 。为看出 $(\beta)$ 蕴含 $(\gamma)$ ，先证明 $(\beta)$ 蕴含 $(\delta)$ 、$(\varepsilon)$ 与 $(\zeta)$ 。为证明 $(\beta)$ 蕴含 $(\zeta)$ ，利用 $(\delta)$ 确立：若 $m \in \mathcal{F}$ 且

$$
u \in \operatorname{Hom} _ {\mathbf {A}} (\mathfrak {m}, \mathrm{P} / \mathscr {F P}),
$$

则存在 $s \in S$ 使 $As \subset m$ ，并且存在 $v \in \operatorname{Hom}_{\mathbf{A}}(As, N/\mathcal{F}N)$ 使图表

$$
\begin{array}{c} \text {As} \xrightarrow {v} \text {N / FN} \\ i \Big \downarrow \qquad \qquad \qquad \qquad \qquad \qquad \qquad \qquad \Big \downarrow p ^ {\prime} \\ \mathfrak {m} \xrightarrow [ u ]{} \text {P / FP} \end{array}
$$

交换，其中 i 是典范单射，$p'$ 是由 p 取商得到的映射。最后，对所有 $s \in S$ ，考虑正合列

$$
0 \longrightarrow \mathrm{N} \longrightarrow \mathrm{A} \xrightarrow {\mu_ {s}} \mathrm{A} \longrightarrow \mathrm{A} / \mathrm{As} \longrightarrow 0
$$

其中 $\mu_s$ 是位似映射 $\lambda \mapsto \lambda s$ ；利用 $(\varepsilon)$ 、$(\zeta)$ 以及《代数》第 I 章 § 8 习题 4。）

**(c)** 由 (b) 推出，若 A 有一个分母在 S 中的左分式环 $(\mathbf{B}, \phi)$ ，则这个环具有下列泛性质：对每个环同态 $f: A \to C$ （它使 $f(s)$ 对所有 $s \in S$ 在 C 中可逆），存在唯一的同态 $g: B \to C$ 使 $f = g \circ \phi$ 。特别地，B 典范地同构于 $A_{F}$ 。

**(d)** A 的分母在 S 中的右分式环的概念类似地定义。由 (c) 推出，若 A 的左分式环与右分式环都存在，则这两个环同构。

**(e)** 设 E 是域 K 上的一个向量空间，$(e_{t})_{t\in I}$ 是 E 的一个基，T 是 E 的张量代数。设 J 是 I 的一个异于 I 的非空子集，S 是由那些 $e_{t}$ （满足 $t\in J$ ）生成的 T 的乘性子集。证明 T 没有分母在 S 中的左分式环或右分式环。

**(f)** 沿用 (e) 的记号，假设 I = N ，考虑 T 对由元素 $e_{0}^{2}$ 、$e_{0}e_{i} - e_{i+1}e_{0}$ （对所有 i > 0）以及 $e_{i}e_{j} - e_{j}e_{i}$ （对 i > 0, j > 0）所生成的双边理想取商所得的商环 A。设 $S'$ 是由诸 $e_{i}$ （对 i > 0）在 A 中的典范像生成的乘性集；证明 A 有分母在 $S'$ 中的左分式环，但没有右分式环。

**(g)** 假设 A 有一个分母在 S 中的左分式环。在集合 $S \times A$ 中，令 R 为 $(s, x)$ 与 $(t, y)$ 之间的关系：「存在 $r \in S$ , $u \in A$ , $v \in A$ 使 r = us = vt 且 ux = vy」。证明 R 是一个等价关系，并在集合 $B = (S \times A)/R$ 上定义一个环结构，使得由 S 与映射 $\phi: A \to B$ （它把 $x \in A$ 映为 $(1, x)$ 的类）所组成的序偶是 A 的一个分母在 S 中的左分式环（利用这样的事实：对 $s \in S$ 与 $t \in S$ ，存在 $u \in A$ 与 $v \in A$ 使 r = us = tv 属于 S）。考虑 $S = A - \{0\}$ 的情形（参见《代数》第 I 章 §9 习题 8）。

## 解答

**(a)** 题给 $\mathfrak l$ 的判准等价于 $A/\mathfrak l$ 的每个元素被某个 $s\in S$ 湮灭。这类模对子模、商、有限直和以及扩张封闭：若 $s$ 湮灭一个元素在商中的像，再用 $t$ 湮灭所得核中元素，则 $ts$ 湮灭原元素。由循环模判准（练习 18）可知 $\mathcal F$ 拓扑化且幂等。其可忽略模恰是这种逐元素被 $S$ 湮灭的模：对一个可忽略的 $x$ 可在其零化子中取 $s\in S$；反之将逐元素性质应用到 $ax$，即得零化子的题给判准。

**(b)** 若已有 $(B,\phi)$，将 $\phi(a)\phi(s)^{-1}$ 表成 $\phi(t)^{-1}\phi(b)$，则 $\phi(ta-bs)=0$。由 (I)，再左乘某个 $s'\in S$ 便得 Ore 关系 $(s't)a=(s'b)s$，这就是 $\beta_1$。若 $as=0$，由 $\phi(s)$ 可逆得 $\phi(a)=0$，(I) 即给 $\beta_2$。

在 $\beta_1,\beta_2$ 下，$\beta_1$ 正说明每个 $As$ 在 $\mathcal F$，且每个 $\mathcal F$ 理想含某个 $s\in S$，故这些循环左理想共尾。$\beta_2$ 说明右乘 $s$ 的核由 $S$ 逐元素湮灭，包含于 $t(A)$，得到 $(\varepsilon)$。若 $N\to P$ 满射，一个局部化类可由 $f:As\to P/t(P)$ 表示。选 $v\in N$ 提升 $f(s)$。若 $a s=0$，由 $\beta_2$ 某个 $t'\in S$ 使 $t'a=0$，于是 $a v\in t(N)$。故 $as\mapsto av\bmod t(N)$ 是良定义的提升，证明满射在局部化后仍满射。连同练习 19(d) 的左正合性，即得 $(\zeta)$。再对右乘 $s$ 考虑 $A\to A$，其核、余核均可忽略（余核为 $A/As$）。故它在局部化后是同构。由练习 19(e) 这是 $Q=A_{\mathcal F}$ 上右乘 $j_A(s)$，所以 $j_A(s)$ 可逆：满射给 $b j_A(s)=1$，单射再给 $j_A(s)b=1$。这是 $(\gamma)$。

若 $(\gamma)$ 成立，$j_A$ 的核为 $t(A)$，故满足 (I)；(II) 即假设。由练习 19(c)，对任一 $x\in Q$，存在 $\mathfrak m\in\mathcal F$ 使 $j_A(\mathfrak m)x\subseteq j_A(A)$。选 $s\in S\cap\mathfrak m$，即得 $x=j_A(s)^{-1}j_A(a)$，所以有 (III)。因此 $(Q,j_A)$ 是左分式环，并证明三性质等价。

**(c)** 用 $\beta_1$ 可取任意两个分母的共同左倍数 $r=us=vt\in S$。如果 $\phi(s)^{-1}\phi(x)=\phi(t)^{-1}\phi(y)$，左乘 $\phi(r)$ 得 $\phi(ux-vy)=0$。由 (I) 再取 $w\in S$ 使 $wux=wvy$，将共同分母换成 $wr$ 后便是 $A$ 内的精确等式。因此给定 $f$，公式 $g(\phi(s)^{-1}\phi(x))=f(s)^{-1}f(x)$ 良定义。用共同左分母可检查加法；对乘积，选 $u\in S,b\in A$ 使 $ux=bt$，则
$$
(\phi(s)^{-1}\phi(x))(\phi(t)^{-1}\phi(y))
 =\phi(us)^{-1}\phi(by),
$$
对 $f$ 也满足同式，故 $g$ 保乘法并保持单位。公式又是必要的，故唯一；任意两个左分式环由此典范同构，尤其与 $Q$ 相同。

**(d)** 对右分式环同样证明 (c) 的泛性质，或者对反环应用 (c)。两个环因此表示同一个使 $S$ 可逆的泛性质，故典范同构。

**(e)** 取 $s=e_j$（$j\in J$）及 $a=e_i$（$i\notin J$）。对每个 $t\in S$，词 $ta$ 以 $e_i$ 结尾，而 $bs$ 的每个非零词以 $e_j$ 结尾，所以左 Ore 等式不可能。类似地 $at$ 起于 $e_i$，$sb$ 的每个非零词起于 $e_j$，故右 Ore 也失败。

**(f)** 令 $B=K[x_1,x_2,\ldots]$，$\sigma(x_i)=x_{i+1}$，写 $z$ 表示 $e_0$ 的像。所给环有正规形 $B\oplus Bz$，乘法由 $z^2=0$、$z b=\sigma(b)z$ 给出：关系可将每个词化到此形，而在此直和空间上按这些公式建立的结合乘法满足全部定义关系，从而两者互逆。$s\in S'$ 是 $B$ 的单项式，且左右乘 $s$ 都单射，因为 $s$、$\sigma(s)$ 在 $B$ 中都非零。故 $\beta_2$ 成立。对 $a=p+qz$，取 $t=s\sigma(s)$、$b=\sigma(s)p+s q z$，则 $ta=bs$。所以左分式环存在。将 $B$ 换成 Laurent 多项式环 $B'=K[x_i^{\pm1}:i\ge1]$、延拓 $\sigma$，得到这个左分式环 $B'\oplus B'z$，因为 $A$ 单射且任意两坐标可同时用一个单项式作左分母。右 Ore 对 $a=z,s=x_1$ 不成立：$zt=x_1 b$ 会要求 $\sigma(t)$ 在 $B$ 中被 $x_1$ 整除，而 $\sigma(t)$ 只含指标至少为 $2$ 的变元。

**(g)** 题末提示的共同左分母应读作 $r=us=vt$。在已有左分式环中，$(s,x)$ 与 $(t,y)$ 的分式相等，当且仅当它们满足 $R$：充分性通过同乘共同分母即得，必要性正是 (c) 用 (I) 对共同分母的加细。故 $R$ 是等价关系，商集到已知分式环的映射为双射；运输该环结构，使 $(1,x)$ 给出题定典范映射。具体说，和用共同分母写作 $(r,ux+vy)$，积按 (c) 的式子写作 $(us,by)$。若 $S=A\setminus\{0\}$ 是乘性集，则 $A$ 无零因子，(I) 使 $\phi$ 单射，且每个非零分式有逆 $\phi(x)^{-1}\phi(s)$。因而所得环是除环；存在条件简化为任意两个非零主左理想有非零交。

---
