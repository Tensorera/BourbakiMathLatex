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

---
