## 题面

¶ a) 设 S 是拓扑群 G 的一个稳定子集。试证 $\mathring{S}$ 与 $\overline{S}$ 都是稳定的，且 $SS\subset\mathring{S}$ 与 $\mathring{SS}\subset\mathring{S}$ 。若此外 S 是开的且 $e\in\overline{S}$ ，则 $S=\mathring{\overline{S}}$ （若 $x\in\overline{S}-S$ ，试证 $x$ 是 S 的一个边缘点）。

b) 在本题的其余部分，G 是一个交换拓扑群，写成加法。对 G 的每个非空子集 A ，用 $s(A)$ 表示所有 $x \in G$ （满足 $x + A \subset A$ 者）组成的集合，即诸集合 A - y （y 取遍 A）的交；设 $b(A) = s(A) \cap s(-A)$ 。集合 $s(A)$ 是 G 的一个稳定子集，而 $b(A)$ 是 G 的一个子群，由所有 $x \in G$ （满足 $x + A = A$ 者）组成。试证：若 F 是 G 的任一非空闭子集，则 $s(F)$ 是闭的。对 G 的每个非空子集 A ，我们有 $s(A) \subset s(\overline{A})$ 与 $s(A) \subset s(\mathring{A})$ ；而若 $A = \mathring{\overline{A}}$ ，则 $s(\mathring{\overline{A}}) = s(\overline{\overline{A}})$ 。

c) 设 $\mathfrak{S}$ 是所有稳定开子集 $S$ （$G$ 的，满足 $0 \notin S$ 者）组成的集合，并设 $\mathfrak{S} \neq \emptyset$ 。则集合 $\mathfrak{S}$ （按包含关系排序）是归纳的；设 $\mathfrak{M} \neq \emptyset$ 是其极大元组成的集合。试证：若 $\mathbf{M} \in \mathfrak{M}$ ，则 $\mathbf{M} = \overline{\mathbf{M}}$ [利用 $a$ ]，且对每个整数 $n > 0$ ，$\mathbf{M}$ 等于所有 $x \in \mathbf{G}$ （满足 $nx \in \mathbf{M}$ 者）组成的集合。此外，子群 $b(\mathbf{M})$ 等于 $\mathbf{M} \cup (-\mathbf{M})$ 在 $\mathbf{G}$ 中的余集（若 $x \notin \mathbf{M}$ 且 $-x \notin \mathbf{M}$ ，考虑诸集合 $kx + \mathbf{M}$ （整数 $k \geqslant 0$ ）的并）；推出 $\mathbf{G} = \mathbf{M} - \mathbf{M}$ 。

一个闭子群 $\mathbf{B}$ （$\mathbf{G}$ 的）称为剩余的，如果存在 $\mathbf{M} \in \mathfrak{M}$ 使得 $\mathbf{B} = b(\mathbf{M})$ 。

d) G 的所有剩余子群的交称为 G 的根，记作 $T_{G}$ 。若 $T_{G}=G$ （相应地，$T_{G}=\{0\}$ ），则称 G 是一个根群（相应地，无根群）。x 属于 $T_{G}$ ，当且仅当 G 的每个包含 x 的稳定开子集也包含 0。由此推出：若 G 是离散的，则 $T_{G}$ 是 G 的挠子群。若 f 是 G 到交换拓扑群 $G'$ 中的任一连续同态，则 $f(T_{G})\subset T_{G'}$ 。若 H 是 G 的一个含于 $T_{G}$ 的子群，则 $T_{G/H}=T_{G}/H$ 。子群 $T_{G}$ 是 G 的子群 H （使 G/H 无根者）中最小的一个。

e) 试证：在 G 的满足 $T_{H} = H$ 的诸子群 H 中，有一个最大的 $H_{0} \subset T_{G}$ ，它是闭的。

$f)$ 若 $\mathbf{T}_{\mathbf{G}} \neq \mathbf{G}$ ，则 $\mathbf{T}_{\mathbf{G}}$ 是开的，当且仅当 $\mathbf{G}$ 中存在一个剩余的开子群[试证：若 $b(\mathbf{M})$ 对某个 $\mathbf{M} \in \mathfrak{M}$ 是开的，则 $\mathbf{T}_{\mathbf{G}} \supset b(\mathbf{M})$ （利用 $e)$ ）]。

## 解答

---
