## 题面

在本习题中，我们承认连续统假设，也就是说，我们把公理 $\langle\mathrm{Card}(\mathbf{R})$ 是最小不可数基数 $\rangle$ 附加到集合论的公理中。$^{(1)}$

**a)** $\mathbf{R}$ 上的每个负担都是原子的（cf. Exer. 11）。

**b)** 设 X 为一个集合，m 为 X 上满足下列性质的负担：对每个满足 $m(A) > 0$ 的 X 的子集 A，存在 A 的子集 B，使得 $0 < m(B) < m(A)$；则 m 为零（对每个整数 $n \geqslant 1$，存在 X 的一个有限划分 $(\mathrm{X}_{n,i})_{i \in \mathrm{I}_n}$，使得 $m(\mathrm{X}_{n,i}) \leqslant 1/n$（对所有 $i \in I_n$）；置 $I = \prod_{n \geqslant 1} I_n$ 与

$\mathrm{X}_{\alpha} = \bigcap_{n\geqslant 1}\mathrm{X}_{n,\alpha_n}$（对 I 中的每个 $\alpha = (\alpha_{n})_{n\geqslant 1}$）；族 $(\mathrm{X}_i)_{i\in \mathrm{I}}$ 是 $\mathbf{X}$ 的一个划分，

$m(X_{i}) = 0$（对每个 $i \in I$），并且 $I$ 上的每个负担由 $a$ ) 知都是原子的；借助 Exer. 9 c) 完成证明。

**c)** 设 X 是一个不存在非平凡 Ulam 超滤子的集合；则 X 上的每个负担都是原子的（否则，由 b)，X 上将存在一个弥散负担 m 与 X 的子集 A，使得 $m(A) > 0$，且对 A 的每个子集 B，$m(B) = 0$ 或 $m(A - B) = 0$；由满足 $m(A) = m(A \cap B)$ 的 X 的子集 B 组成的集合 U 将是 X 上的一个非平凡 Ulam 超滤子）。

**d)** 证明 $2^{\mathfrak{c}}$ 对每个 Ulam 基数 $\mathfrak{c}$ 都是 Ulam 基数（由 $c$ )，只须证明：若 $C$ 是具有基数 $\mathfrak{c}$ 的集合，则每个 Ulam 超滤子 $\mathfrak{U}$（在 $X = \{0,1\}^{C}$ 上）都是平凡的；给 $C$ 装备一个良序结构，并用超限归纳定义一个族 $s = (s_{\alpha})_{\alpha \in C}$（由 $\{0,1\}$ 中元素组成），使得由 $x = (x_{\alpha})_{\alpha \in C}$（$X$ 中满足 $x_{\alpha}=s_{\alpha}$（对所有 $\alpha\leqslant\beta$）者）组成的集合属于 $\mathfrak{U}$，对每个 $\beta\in\mathrm{C}$（cf. Exer. 12）；于是 $s$ 属于 $\mathfrak{U}$ 的每个元素）。$^{(2)}$

## 解答

**a)** 连续统假设下 $|\mathbf R|=\aleph_1$，它由习题 11 为 Ulam 型，故结论成立。

**b)** 对每个 $n$，由习题 6 的无原子分割结论，从 $X$ 逐次割出质量 $1/n$ 的块，最后留下质量不超过 $1/n$ 的余块。因为 $m(X)<\infty$，只需有限次，得所述有限划分。令 $I$ 和 $X_\alpha$ 如题，$X_\alpha$ 两两不交且覆盖 $X$，每一块测度至多为 $1/n$ 对每个 $n$ 成立，故为零。$I$ 为有限集的可数积，其基数至多为 $|\mathbf R|$（可嵌入 $\mathbf N^{\mathbf N}$），故由 a) 及习题 11 为 Ulam 型。习题 9(c) 给出 $m(X)=\sum_\alpha m(X_\alpha)=0$。

**c)** 若有非原子型负担，由习题 9(a) 取其非零弥散部分 $m$。b) 表明它不能满足每个正测度集都可非平凡分割的条件。所以有正测度集 $A$，使其每个子集 $C$ 的测度为 $0$ 或 $m(A)$。于是 $B\mapsto m(A\cap B)/m(A)$ 是取 $0,1$ 的非零负担，依习题 12 给出 Ulam 超滤子。由于 $m$ 弥散，没有任何单点集在该超滤子中，故它非主，矛盾。

**d)** 令 $X=\{0,1\}^C$，其中 $|C|=\mathfrak c$ 为 Ulam 型。对任一 Ulam 超滤子 $\mathfrak U$ 以及每个 $\alpha\in C$，恰有一个坐标块 $\{x:x_\alpha=s_\alpha\}$ 属于 $\mathfrak U$，因为两个坐标块互为补集。用习题 12 一次对全体这些坐标块求交，得其交 $\{s\}$ 也属于 $\mathfrak U$。所以所有 Ulam 超滤子都是主的，由 c) 得 $2^{\mathfrak c}$ 为 Ulam 型。

---
