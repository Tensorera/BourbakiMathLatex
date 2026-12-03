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

---
