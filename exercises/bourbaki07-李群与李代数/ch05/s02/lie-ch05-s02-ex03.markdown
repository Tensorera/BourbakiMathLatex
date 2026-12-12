## 题面

**第 3 题** ¶

设 V 是一个以 $e_1, \ldots, e_l$ 为基的复 Hilbert 空间。对 $1 \leqslant i \leqslant l$，设 $s_i$ 是一个酉伪反射，其向量为 $e_i$，使得 $s_i(e_i) = c_i e_i$，其中 $c_i \neq 1$；V 的一个元素在 $s_i$ 下不变当且仅当它与 $e_i$ 正交。设 W 是 $\mathbf{GL}(V)$ 的一个子群，由诸 $s_i$ 生成。

**a)** 设 $i$ 是一个 $\geqslant 1$ 的整数。证明 $\bigwedge^{i}\mathrm{V}$ 中在 W 下不变的元素都是零。（对 $l$ 用归纳法论证；若 $\mathrm{V}'$ 是 V 中由 $e_1, \ldots, e_{l-1}$ 生成的子空间，且 $e$ 是一个与 $\mathrm{V}'$ 正交的非零向量，则 $\bigwedge^{i}\mathrm{V}$ 的任何元素都可以写成 $a + (b \wedge e)$ 的形式，其中 $a \in \bigwedge^{i}\mathrm{V}'$，$b \in \bigwedge^{i-1}\mathrm{V}'$；若 $a + (b \wedge e)$ 在 W 下不变，则 $a$ 与 $b$ 在子群 $\mathrm{W}'$（由 $s_1, \ldots, s_{l-1}$ 生成）下不变，于是归纳假设适用。）

**b)** 假设 W 有限。利用 a) 证明：对 V 的任何自同态 A，

$$
\begin{array}{c} \sum_ {w \in \mathrm{W}} \det (\mathrm{A} - w) = \operatorname{Card} (\mathrm{W}). \det (\mathrm{A}) \\ \sum_ {w \in \mathrm{W}} \det (1 - \mathrm{A} w) = \operatorname{Card} (\mathrm{W}). \end{array}
$$

由此推出，对任何 $A \in \text{End}(V)$，存在 $w \in W$ 使得 Aw 没有非零的不动点。

**c)** 设 $\Gamma$ 是以 $[1,l]$ 为顶点集的图，其棱是那些集合 $\{i,j\}$，使得 $e_{i}$ 与 $e_{j}$ 不正交。证明 V 是单 W-模当且仅当 $\Gamma$ 连通且非空。

**d)** 假设 V 是一个单 W-模。证明 W-模 $\bigwedge^{i}V$（$0 \leqslant i \leqslant l$）都是单模。（证明存在一个整数 j 使得图 $\Gamma - \{j\}$ 连通。对 l 用归纳法论证，并对子空间 $V'$（由诸 $e_{i}, i \neq j$ 生成）应用归纳假设。）证明这些模两两不同构 $^{6}$。

## 解答

a) 对任一 \(j\)，写 \(V=\mathbb C e_j\oplus e_j^\perp\)。于是 \(s_j\) 在 \(\bigwedge^i(e_j^\perp)\) 为恒等，在 \(e_j\wedge\bigwedge^{i-1}(e_j^\perp)\) 的特征值为 \(c_j\ne1\)，所以其不变空间就是前者，亦即由协向量 \(\langle -,e_j\rangle\) 作缩并的核。各协向量组成 \(V^*\) 的一组基。次数 \(i\ge1\) 的外积元素若被每个基协向量缩并为零，则它被所有协向量缩并为零，按基外积展开即知它为零。

b) 对 \(0\le i\le l\)，令 \(P_i=|W|^{-1}\sum_{w\in W}\bigwedge^i w\)。平均算子投影到不变空间，故 \(P_i=0\) 当 \(i\ge1\)、\(P_0=1\)。用 \(\det(1-T)=\sum_i(-1)^i\operatorname{tr}(\bigwedge^i T)\)，得
\[
\sum_w\det(1-Aw)=|W|\sum_i(-1)^i\operatorname{tr}((\bigwedge^i A)P_i)=|W|.
\]
\(A\) 可逆时，将 \(A^{-1}\) 代入并乘以 \(\det A\) 给出另一个恒等式。两边是 \(A\) 的矩阵元的多项式，故等式对任意 \(A\) 成立。第二式保证某个 \(\det(1-Aw)\ne0\)，故 \(Aw\) 没有非零不动点。

c) 若 \(U\subset V\) 为不变子空间，正交投影与各 \(s_j\) 交换，故使每个特征直线 \(\mathbb C e_j\) 稳定。投影的幂等性说明 \(e_j\) 属于 \(U\) 或 \(U^\perp\)。若图连通，所有 \(e_j\) 必在同一侧，于是 \(U=V\) 或 \(0\)。反之，各非空连通分支张成的子空间彼此正交，并分别对 \(W\) 不变；若图空则 \(V=0\)，也非单模。

d) 对 \(l\) 归纳。在连通图的一棵生成树上取叶子 \(j\)，删去它后剩余图连通。令 \(V'=\sum_{k\ne j}\mathbb C e_k\)、\(V'^\perp=\mathbb C e\)，\(W'=\langle s_k:k\ne j\rangle\)。由归纳，对 \(0<i<l\)，限制到 \(W'\) 的分解
\[
\bigwedge^i V=\bigwedge^i V'\oplus e\wedge\bigwedge^{i-1}V'
\]
由两个不等价的单模组成。从而 \(W\)-不变的正交投影在每块上只能为零或恒等。第一块不受 \(s_j\) 保持：在 \(V'\) 取一个不与 \(e_j\) 正交的向量 \(v\)，另在 \(V'\cap e_j^\perp\) 取 \(i-1\) 个独立向量。后者固定，但 \(s_jv-v\) 是 \(e_j\) 的非零倍数，有非零的 \(e\) 分量，故所得外积移出第一块。第二块为其正交补，也不受 \(s_j\) 保持。故无非平凡 \(W\)-不变投影，两个端次数的外幂则为一维。

最后固定一个 \(s_j\)。在 \(\bigwedge^i V\) 中，它的 \(c_j\) 特征空间维数占总维数的比例为 \(\binom{l-1}{i-1}/\binom li=i/l\)（\(i=0\) 时为零）。不同比例排除同构，也为归纳提供了各块的不等价性。

---
