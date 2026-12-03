## 题面

设 $\mathbf{X}$ 为一个不可数的无限集，带有一个良序关系，记作 $x \leqslant y$。对每个 $x \in \mathbf{X}$，用 $\mathrm{I}(x)$ 表示 $y \in \mathbf{X}$ 中满足 $y < x$ 的 y 所成的集合。我们作下列假设：$\alpha$ ) 存在一个最大元素 $a$（在 $\mathbf{X}$ 中）；$\beta$ ) 严格小于 $\operatorname{Card}(\mathbf{X})$ 的基数所成的集合有一个最大元素 $\mathfrak{c}$；$\gamma$ ) 对每个 $x$（在 $\mathrm{I}(a)$ 中），有 $\operatorname{Card}(\mathrm{I}(x)) \leqslant \mathfrak{c}$，且集合 $\mathbf{Y}$（由 $x \in \mathbf{X}$ 中使 $\operatorname{Card}(\mathrm{I}(x)) = \mathfrak{c}$ 的 x 组成）非空；

$\delta)$ 基数 $\leqslant \mathfrak{c}$ 的集合上的每个负担都是原子的。证明 X 上的每个负担都是原子的。可以按如下方式用反证法论证：设 $m$ 为 X 上的一个非零弥散负担。用 $b$ 表示 Y 的最小元素，并对每个 $x \in I(a)$，令 $f_x$ 为 $I(x)$ 到 $I(b)$ 中的一个单射。对每对 $(x,y) \in I(a) \times I(b)$，用 $A_{x,y}$ 表示由元素 $z \in X$（满足 $x < z < a$ 且 $f_z(x) = y$）所成的集合；对每个 $x \in I(a)$，用 $M_x$ 表示由 $y \in I(b)$（满足 $m(A_{x,y}) > 0$）所成的集合，并对每个 $y \in I(b)$，用 $N_y$ 表示由 $x \in I(a)$（满足 $m(A_{x,y}) > 0$）所成的集合。利用 Exer. 9 c)，证明 $m(X) = \sum_{y \in I(b)} m(A_{x,y})$；由此推出集合 $M_x$ 对每个 $x \in I(a)$ 都是可数的且非空；再证明每个集合 $N_y$ 都是可数的，并由此得出矛盾 $\text{Card}(X) = c$。

## 解答

---
