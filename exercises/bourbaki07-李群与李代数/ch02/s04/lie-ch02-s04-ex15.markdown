## 题面

**第 15 题** ¶

在下列习题中，字母 G 表示一个群。

沿用上题的记号，假设 G 是幂零群。令 $i: \mathbf{G} \to \overline{\mathbf{G}}$ 是从 G 到幂零群 $\overline{\mathbf{G}}$ 的同态。若满足下列条件，则称 $(i, \overline{\mathbf{G}})$ 为 G 的 P-包络：

**(i)** $\overline{\mathbf{G}}$ 是 P-可除且 P-无挠的。

**(ii)** $i$ 的核是 G 的 P-挠元素集合。

**(iii)** $i(\mathbf{G})$ 在 $\overline{\mathbf{G}}$ 中的 P-饱和等于 $\overline{\mathbf{G}}$。

**(a)** 令 $(i, \overline{\mathbf{G}})$ 是 G 的一个 P-包络，L 是 P-可除、P-无挠的幂零群。证明对每个同态 $f\colon \mathbf{G} \to \mathbf{L}$，存在唯一的同态 $\bar{f}\colon \overline{\mathbf{G}} \to \mathbf{L}$，满足 $\bar{f} \circ i = f$（将其归结为 G 是 P-无挠的情形，并使用习题 14 (d)）。推出若 G 有 P-包络，$\dagger$ 则它在同构意义下唯一。

**(b)** 令 $(i, \overline{\mathbf{G}})$ 是 G 的一个 P-包络，令 H 是 G 的一个子群，令 $\overline{\mathbf{H}}$ 是 $i(\mathbf{H})$ 在 $\overline{\mathbf{G}}$ 中的 P-包络，并令 $i_{\mathbf{H}}: \mathbf{H} \to \overline{\mathbf{H}}$ 是由 $i$ 诱导的同态。证明 $(i_{\mathbf{H}}, \overline{\mathbf{H}})$ 是 H 的一个 P-包络。

假设 H 是 G 的正规子群。则 $\bar{H}$ 是 $\bar{G}$ 的正规子群，参见~习题 14 (b)；若 $i_{G/H}: G/H \to \overline{G}/\overline{H}$ 是由 i 诱导的同态，证明 $(i_{G/H}, \overline{G}/\overline{H})$ 是 G/H 的一个 P-包络。

## 解答

**(a)** 到 $P$-无挠的 $L$ 的同态必消灭 $G$ 的全部 $P$-挠元素，故通过 $i(G)$。由定义，$i(G)$ 在 $\bar G$ 中的 $P$-饱和就是 $\bar G$。应用第 14 题 (d)，得到唯一延拓 $\bar f$。若有两个包络，分别用对方作目标得到双向映射，其复合延拓各自的典范同态，由唯一性等于恒等，所以两包络同构。

**(b)** 此处 $\bar H$ 是 $i(H)$ 在 $\bar G$ 中的 $P$-饱和。第 14 题 (a) 表明它是 $P$-可除子群，且继承 $P$-无挠性。$i_H$ 的核是 $H$ 的 $P$-挠元素，像在其中的饱和为全部 $\bar H$，故满足定义。

若 $H\lhd G$，则 $i(H)\lhd i(G)$，由第 14 题 (b)，饱和 $\bar H$ 正规于 $\bar G$，且商 $P$-无挠。商继承 $\bar G$ 的 $P$-可除性。任一 $\bar G/\bar H$ 的元素，先把其代表取某个 $P$-次幂落在 $i(G)$，可知商中的诱导像依然饱和到整个商。若 $gH$ 在 $i_{G/H}$ 的核中，则 $i(g)\in\bar H$，故存在 $P$-整数 $s$ 与 $h\in H$ 使 $i(g^s)=i(h)$。于是 $g^s h^{-1}$ 为 $P$-挠元，某个 $P$-次幂为单位；在 $G/H$ 中这意味着 $gH$ 为 $P$-挠类。反向任一这样的挠类在 $P$-无挠目标中消失。因此核恰为 $P$-挠元素，完成验证。

---
