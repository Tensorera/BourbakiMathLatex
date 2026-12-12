## 题面

¶ 设 X 是 Hausdorff 一致空间，U 是它的一致结构，F(X) 是 X 的所有非空闭子集组成的集。设 F(X) 赋有由 § 1 习题 5 a) 中定义的一致结构 U 诱导的一致结构。

a) 证明若 $X'$ 准紧，则 $\mathfrak{F}(\mathbf{X})$ 亦然。[若 $(\mathbf{A}_{i})$ 是 X 的由 V-小集（V 对称）组成的有限覆盖，证明诸集合 $\tilde{\mathbf{V}}(\mathbf{B}_{k})$ 覆盖 $\mathfrak{F}(\mathbf{X})$，其中诸 $B_{k}$ 取遍诸集 $A_{i}]$ 的所有并。

b) 点 $\mathbf{A} \in \mathfrak{F}(\mathbf{X})$ 具有如下性质：$\mathbf{A}$ 在 $\mathfrak{G}(\tilde{\mathcal{U}})$ 于 $\mathfrak{F}(\mathbf{X})$ 上诱导的拓扑中的每个邻域，都包含 $\mathbf{A}$ 在 $\mathfrak{G}_{\Theta}$（第一章 § 8 习题 12）于 $\mathfrak{F}(\mathbf{X})$ 上诱导的拓扑中的一个邻域，当且仅当 $\mathbf{A}$ 准紧。

c) 证明拓扑 $\mathfrak{G}(\mathfrak{U})$ 与 $\mathfrak{G}_{\Theta}$ 在集 $\mathfrak{K}(\mathbf{X})$（由 $\mathbf{X}$ 的紧子集组成）上诱导相同的拓扑[利用 $b$ ) 及 §1 习题 5]。

## 解答

**(a)** 对称邻近集 $V$ 给定后，用有限个 $V$-小集 $A_i$ 覆盖 $X$，各选一点 $a_i\in A_i$。对任一非空闭集 $M$，取所有与其相交的 $A_i$ 的指标集 $J$，令 $B_J=\{a_i:i\in J\}$。$M$ 每一点与对应的 $a_i$ $V$-接近，反向 $B_J$ 的各点也与某个 $M$ 点 $V$-接近。因此 $(M,B_J)\in\widetilde V$。$B_J$ 为非空有限闭集，且可能的 $J$ 有限，故有限个 $\widetilde V$-球覆盖整个超空间。这对各个 $V$ 成立，给出预紧性。

**(b)** $\mathcal C_\Theta$ 的基本邻域形如：集合应包含于给定开集 $G$，且与指定的有限多个开集相交。若 $A$ 预紧，给定对称 $V$，取开对称 $W$ 使 $W^2\subseteq V$。可用有限个 $W(a_i)$ 覆盖 $A$，其中 $a_i\in A$。规定 $M$ 含于这些开球的并，且与每个开球相交。这是 $A$ 的一个 $\mathcal C_\Theta$ 邻域。任一点 $M$ 在某个 $W(a_i)$ 内，所以靠近 $A$；任一点 $A$ 也在某个 $W(a_i)$ 内，并可用 $M$ 在同一球中的一点作为 $V$-近的见证。故该邻域包含于 $\widetilde V(A)$。

反向，若每个 $\widetilde V(A)$ 含一个这样的 $\mathcal C_\Theta$ 邻域，在 $A$ 内对有限多个所需命中的开集各选一点（若无命中条件任取一点）。所得非空有限闭集 $B\subseteq A$ 属于该邻域，所以 $A\subseteq V(B)$。对所有 $V$ 成立，故 $A$ 预紧。

**(c)** 紧集预紧，因此 (b) 在这些点给出 $\mathcal C_\Theta$ 至少和一致拓扑同样细。反向，命中开集的条件在一致拓扑中开（§1 习题 5(b)）。若紧集 $A$ 包含于开集 $G$，对每个 $a\in A$ 取对称 $W_a$ 使 $W_a^2(a)\subseteq G$。由紧性取有限个 $W_a(a)$ 覆盖 $A$，把对应 $W_a$ 相交为 $V$，得到 $V(A)\subseteq G$。于是 $M\subseteq G$ 也是 $A$ 的一致邻域条件。两类条件都保持，故两个诱导拓扑相同。

---
