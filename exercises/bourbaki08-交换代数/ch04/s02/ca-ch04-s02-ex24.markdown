## 题面

**第 24 题** ¶

在 Lasker 环 A（习题 23）中，设 $p_1, p_2, p_3$ 是三个不同的素理想，满足 $p_1 \subset p_2 \subset p_3$ ；设 $x_2 \in p_2 - p_1, x_3 \in p_3 - p_2$ 。如有必要，把 $p_2$ 与 $p_3$ 分别换成含于 $p_2, p_3$ 且分别含 $x_2$ 与 $x_3$ 的素理想，我们便可设 $p_2$ 在 $\operatorname{Ass}_f(A / (p_1 + Ax_2))$ 中极小，且 $p_3$ 在 $\operatorname{Ass}_f(A / p_2 + Ax_3)$ 中极小。考察理想 $a = p_1 + x_2p_3$ 。

**(a)** 证明 $x_{2} \notin \mathfrak{a}$ ，且 $x_{3}^{k} \notin \mathfrak{a}$ 对每个整数 $k > 0$ 成立；由此推出 $\mathfrak{a}$ 在 A 中不是准素的。证明 $\mathfrak{p}_{2}$ 是 $\operatorname{Ass}_f(\mathbf{A} / \mathfrak{a})$ 的极小元。

**(b)** 设 $\mathfrak{a} = \bigcap_{i=1}^{n} \mathfrak{q}_i$ 是 $\mathfrak{a}$ 在 $\mathbf{A}$ 中的一个既约准素分解，$\mathfrak{p}_i'$ 是 $\mathfrak{q}_i$ 的根；设 $\mathfrak{p}_3 \notin \mathfrak{p}_i'$ 对 $1 \leqslant i \leqslant s$ 成立，$\mathfrak{p}_3 \subset \mathfrak{p}_i'$ 对 $s + 1 \leqslant i \leqslant n$ 成立；证明必有 $s < n$ ，且 $x_2 \in \mathfrak{q}_i$ 对 $1 \leqslant i \leqslant s$ 成立。证明存在指标 $i \geqslant s + 1$ 使 $\mathfrak{p}_3 = \mathfrak{p}_i'$ 。（用反证法论证：在相反情形，将存在 $y \notin \mathfrak{p}_3$ 使得 $y \in \mathfrak{q}_i$ 对所有 $i \geqslant s + 1$ 成立；于是 $x_2y \in \mathfrak{a}$ ，证明这个关系与 $y \notin \mathfrak{p}_3$ 矛盾。）

由此得出 $\mathfrak{p}_3$ 是 $\operatorname{Ass}_f(A / a)$ 的一个非极小元；我们用 $\mathfrak{q}_3'$ 表示 $a$ 在 $A$ 中的、在上面的分解中对应于它的准素分量。

**(c)** 设 $\mathfrak{b} = \mathfrak{p}_2 \cap \mathfrak{q}_3'$ ；另一方面，设 $m > 0$ 使得 $x_3^m \in \mathfrak{q}_3'$ ，并设 $\mathfrak{c} = \mathfrak{b} + Ax_3^{2m}$ 。证明 $\mathfrak{c}$ 关于 $\mathfrak{p}_3$ 的饱和是一个 $\mathfrak{p}_3$ -准素理想 $\mathfrak{q}_3''$ （证明 $\mathfrak{p}_3$ 的每个元素都有一个幂在 $\mathfrak{q}_3''$ 中，方法是利用 $\mathfrak{p}_2 + Ax_3$ 关于 $\mathfrak{p}_3$ 的饱和是准素的这一事实）。另一方面证明 $x_3^m \notin \mathfrak{q}_3''$ ，且 $\mathfrak{b} = \mathfrak{p}_2 \cap \mathfrak{q}_3''$ ；于是理想 $\mathfrak{b}$ 有两个不同的既约准素分解。

## 解答

---
