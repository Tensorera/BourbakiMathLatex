## 题面

**第 17 题** ¶

设 A 是环，M 是 A-模。若存在 $x \in \mathbf{M}$ 使 p 是包含 Ann(x) 的素理想组成的集的极小元，则称 A 的素理想 p 弱伴随于 M；我们用 $\operatorname{Ass}_{f}(\mathbf{M})$ 表示弱伴随于 M 的理想组成的集。那么 $\operatorname{Ass}(\mathbf{M}) \subset \operatorname{Ass}_{f}(\mathbf{M})$ 。

**(a)** 证明关系 $\mathbf{M} \neq 0$ 等价于 $\operatorname{Ass}_f(\mathbf{M}) \neq \varnothing$ 。

**(b)** 要使 $a \in \mathbf{A}$ 满足 $a_{\mathbf{M}}$ 是单射，必须且只需 $a$ 不属于 $\operatorname{Ass}_f(\mathbf{M})$ 的任何元素（注意，若 $a$ 属于某个理想 $\operatorname{Ann}(x)$ 的根，其中 $x \neq 0$ 在 $\mathbf{M}$ 中，则存在 $y \neq 0$ 于 $\mathbf{M}$ 中，使 $a \in \operatorname{Ann}(y)$ 。要证条件必要，考虑环 $\operatorname{A}/\operatorname{Ann}(x)$ ，把它化为证明：在环 $\mathbf{A}$ 中，属于素理想 $p$ （它在 $\mathbf{A}$ 的素理想组成的集中极小）的每个元素必是零因子（第 II 章，§ 2，第 6 节，命题 12）。）

要使 $a \in A$ 满足 $a_{M}$ 是殆幂零的，必须且只需 a 属于 $\operatorname{Ass}_{f}(M)$ 的所有元素。

**(c)** 若 $\mathbf{N}$ 是 $\mathbf{M}$ 的子模，则

$$
\operatorname{Ass} _ {f} (\mathbf {N}) \subset \operatorname{Ass} _ {f} (\mathbf {M}) \subset \operatorname{Ass} _ {f} (\mathbf {N}) \cup \operatorname{Ass} _ {f} (\mathbf {M} / \mathbf {N}).
$$

（注意，若 $\mathfrak{p}$ 是素理想，$a \notin \mathfrak{p}$ ，$x \in \mathbf{M}$ 满足 $ax \in \mathbf{N}$ 且 $\operatorname{Ann}(x) \subset \mathfrak{p}$ ，则 $\operatorname{Ann}(ax) \subset \mathfrak{p}$ 。）

**(d)** 设 S 是 A 的乘性子集，$\Phi$ 是 A 中与 S 不相交的素理想组成的集。证明 $p \mapsto S^{-1}p$ 是从 $\operatorname{Ass}_{f}(M) \cap \Phi$ 到 $\operatorname{Ass}_{f}(S^{-1}M)$ 上的双射。（注意，在典范映射 $A \to S^{-1}A$ 下，元素 x/s（其中 $x \in M$ ，$s \in S$ ）的零化子的原像是 $\operatorname{Ann}(x)$ 关于 S 的饱和。）

**(e)** 设 S 是 A 的乘性子集；证明：若 N 是典范同态 $M \to S^{-1}M$ 的核，则 $\operatorname{Ass}_{f}(N)$ 是由 $p \in \operatorname{Ass}_{f}(M)$ 中与 S 相交者组成的集，而 $\operatorname{Ass}_{f}(M/N)$ 是由 $p \in \operatorname{Ass}_{f}(M)$ 中与 S 不相交者组成的集。（为证后一点，考虑在包含 $\operatorname{Ann}(\bar{y})$ 的理想中极小的素理想 q，其中 $\bar{y} \in M/N$ ；注意，若 $y \in \bar{y}$ 且 $t \in q$ ，则存在 $c \notin q$ 及整数 n > 0 使 $ct^{n}y \in N$ （第 II 章，§2，第 6 节，命题 12）；先由此推出 $q \cap S = \varnothing$ 。存在 $s \in S$ 使 $sct^{n}y = 0$ ；由此断定不可能有素理想 $q' \neq q$ 使 $\operatorname{Ann}(y) \subset q' \subset q$ 。）

**(f)** 要使 $\mathbf{A}$ 的素理想属于 $\operatorname{Supp}(\mathbf{M})$ ，必须且只需它包含 $\operatorname{Ass}_f(\mathbf{M})$ 的一个元素。

**(g)** 证明：若 A 是 Noether 环，则 $\operatorname{Ass}_f(M) = \operatorname{Ass}(M)$ 。

**(h)** 若 $\mathbf{A}$ 是绝对平坦环，则 $\operatorname{Ass}_f(\mathbf{A}) = \operatorname{Spec}(\mathbf{A})$ 。

**(i)** 对每个 A-模 E，从 E 到乘积

$\prod_{p\in\mathrm{Ass}_{f}(\mathbf{E})}\mathrm{E}_{p}$ 的典范同态是单射；换言之，$\{0\}$ 在 E 中关于诸理想 $p\in\mathrm{Ass}_{f}(\mathbf{E})$ 的饱和的交化为 0。类似地推广习题 12。

**(j)** 设 M 是有限生成 A-模。证明包含 $\mathfrak{a} = \text{Ann}(M)$ 的素理想组成的集的极小元都属于 $\text{Ass}_{f}(M)$ （若 $(x_{i})_{1 \leq i \leq n}$ 是 M 的生成系，证明这样的理想包含某个 $\text{Ann}(x_{i})$ ）。由此推出 $\text{Ass}_{f}(A/a)$ 含于 $\text{Ass}_{f}(M)$ （若素理想 p 包含元素 $\alpha \in A$ 模 a 的类的零化子，注意 p 包含 M 的子模 $\alpha M$ 的零化子）；证明 $\text{Ass}_{f}(A/a)$ 、$\text{Ass}(M)$ 与包含 a 的素理想组成的集有相同的极小元。

## 解答

**(a)** 若 $x\ne0$，$\operatorname{Ann}x$ 为真理想，故它上方有极小素理想。反之能给出弱伴随素理想的元素必非零。

**(b)** 若 $a$ 属于某个在 $\operatorname{Ann}x$ 上极小的 $\mathfrak p$，则在 $(A/\operatorname{Ann}x)_\mathfrak p$ 中，$a$ 属于唯一素理想，因而幂零。于是存在 $s\notin\mathfrak p$ 及 $n\ge1$ 使 $a^n s x=0$，且 $sx\ne0$。对 $sx$ 取这样的最小 $n$，则 $a^{n-1}sx$ 非零且被 $a$ 零化。反过来，若 $ax=0$ 且 $x\ne0$，取 $\operatorname{Ann}x$ 上任一极小素理想，它包含 $a$。这证明倍乘判据。又殆幂零等价于对每个 $x$ 有 $a\in\sqrt{\operatorname{Ann}x}$，而根理想是其上极小素理想的交，给出第二个判据。

**(c)** 左包含直接。取 $\mathfrak p$ 在 $\operatorname{Ann}x$ 上极小。若 $\operatorname{Ann}(x+N)\subseteq\mathfrak p$，则 $\mathfrak p$ 在该较大零化子上也极小，故属于 $\operatorname{Ass}_f(M/N)$。否则有 $a\notin\mathfrak p$ 且 $ax\in N$。此时 $\operatorname{Ann}x\subseteq\operatorname{Ann}(ax)\subseteq\mathfrak p$，后一包含由素性给出，故 $\mathfrak p$ 在中间理想上极小，属于 $\operatorname{Ass}_f(N)$。

**(d)** $x/s$ 的零化子的收缩是 $\operatorname{Ann}x$ 的 $S$-饱和。如果 $\mathfrak p$ 在原零化子上极小且与 $S$ 不交，则它包含饱和理想，亦在其上极小，因此扩张后弱伴随。反过来，若与 $S$ 不交的 $\mathfrak p$ 在饱和理想上极小，选原零化子上包含在 $\mathfrak p$ 内的极小素理想 $\mathfrak q$。$\mathfrak q$ 也不交 $S$，故包含饱和理想，因此 $\mathfrak q=\mathfrak p$。结合局部化的素理想对应即得双射。

**(e)** 记 $N=\ker(M\to S^{-1}M)$。$N$ 的每个元素被某个 $s\in S$ 零化，故其弱伴随素理想交 $S$。反之，若 $\mathfrak p$ 在 $\operatorname{Ann}x$ 上极小且含 $s\in S$，如 (b) 有 $t\notin\mathfrak p$ 使 $s^n tx=0$，故 $tx\in N$，且 $\operatorname{Ann}x\subseteq\operatorname{Ann}(tx)\subseteq\mathfrak p$。因而 $\mathfrak p$ 弱伴随于 $N$。对于 $M/N$，各 $s\in S$ 的倍乘均单射，因为它嵌入 $S^{-1}M$，由 (b) 其弱伴随素理想皆与 $S$ 不交。又 $S^{-1}(M/N)=S^{-1}M$，对两模使用 (d) 即得所述第二个等式。

**(f)** 按 (a)，$M_\mathfrak p\ne0$ 等价于该局部化有弱伴随素理想，再由 (d) 等价于存在 $\mathfrak q\in\operatorname{Ass}_f(M)$、$\mathfrak q\subseteq\mathfrak p$。

**(g)** 若 $A$ Noether 且 $\mathfrak p$ 在 $\operatorname{Ann}x$ 上极小，$(Ax)_\mathfrak p$ 的支撑仅为 $\mathfrak pA_\mathfrak p$，且它非零。Noether 环上非零模有伴随素理想，故该唯一点伴随于这个局部化。由通常伴随素理想的 Noether 局部化定理，$\mathfrak p\in\operatorname{Ass}(Ax)\subseteq\operatorname{Ass}(M)$。另一包含由定义。

**(h)** 绝对平坦环中各素理想均极大，又无严格素包含，故全是 $0=\operatorname{Ann}(1)$ 上的极小素理想。

**(i)** 对每个非零 $x$ 取在 $\operatorname{Ann}x$ 上极小的 $\mathfrak p$，则 $x/1\ne0$，故典范乘积映射单射。第 12 题的证明可推广至 $\operatorname{Ass}_f(A)$ 有限的环：局部有限生成仍给有限个总坐标，再用此单射检测各坐标。更一般，可用任一有限的能检测 $A$ 的局部化族。若要求在无限弱伴随集合上逐点有限生成就推出 $P$ 有限生成，则不成立。取绝对平坦环 $A=\prod_{n\ge1} k$、$P=\bigoplus_n Ae_n$，$e_n$ 为坐标幂等元。$P$ 投射但不有限生成；在任一素处最多一个 $e_n$ 变为 $1$，其余均为零，所以 $P_\mathfrak p$ 为零或秩一自由模。

**(j)** 有限生成系 $x_i$ 给出 $\mathfrak a=\bigcap_i\operatorname{Ann}x_i$。在 $\mathfrak a$ 上极小的素理想包含至少一个 $\operatorname{Ann}x_i$，且在该理想上也极小，故属于 $\operatorname{Ass}_f(M)$。若 $\mathfrak p$ 弱伴随于 $A/\mathfrak a$，它在某个 $\mathfrak a:\alpha$ 上极小，而后者等于 $\operatorname{Ann}(\alpha M)$。应用刚证的结论于有限生成子模 $\alpha M$，得 $\mathfrak p\in\operatorname{Ass}_f(M)$。三集合中正确的是 $\operatorname{Ass}_f(A/\mathfrak a)$、$\operatorname{Ass}_f(M)$、$V(\mathfrak a)$ 具有相同极小点：它们包含 $V(\mathfrak a)$ 的全部极小点且都包含于 $V(\mathfrak a)$。英文本最后一处将 $\operatorname{Ass}_f(M)$ 印为 $\operatorname{Ass}(M)$，在一般环上错误，例如第 1 题 (b) 取 $M=A$，后者为空而全谱非空。

---
