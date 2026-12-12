## 题面

设 $\mathbf{X}$ 为一个不可数的无限集，带有一个良序关系，记作 $x \leqslant y$。对每个 $x \in \mathbf{X}$，用 $\mathrm{I}(x)$ 表示 $y \in \mathbf{X}$ 中满足 $y < x$ 的 y 所成的集合。我们作下列假设：$\alpha$ ) 存在一个最大元素 $a$（在 $\mathbf{X}$ 中）；$\beta$ ) 严格小于 $\operatorname{Card}(\mathbf{X})$ 的基数所成的集合有一个最大元素 $\mathfrak{c}$；$\gamma$ ) 对每个 $x$（在 $\mathrm{I}(a)$ 中），有 $\operatorname{Card}(\mathrm{I}(x)) \leqslant \mathfrak{c}$，且集合 $\mathbf{Y}$（由 $x \in \mathbf{X}$ 中使 $\operatorname{Card}(\mathrm{I}(x)) = \mathfrak{c}$ 的 x 组成）非空；

$\delta)$ 基数 $\leqslant \mathfrak{c}$ 的集合上的每个负担都是原子的。证明 X 上的每个负担都是原子的。可以按如下方式用反证法论证：设 $m$ 为 X 上的一个非零弥散负担。用 $b$ 表示 Y 的最小元素，并对每个 $x \in I(a)$，令 $f_x$ 为 $I(x)$ 到 $I(b)$ 中的一个单射。对每对 $(x,y) \in I(a) \times I(b)$，用 $A_{x,y}$ 表示由元素 $z \in X$（满足 $x < z < a$ 且 $f_z(x) = y$）所成的集合；对每个 $x \in I(a)$，用 $M_x$ 表示由 $y \in I(b)$（满足 $m(A_{x,y}) > 0$）所成的集合，并对每个 $y \in I(b)$，用 $N_y$ 表示由 $x \in I(a)$（满足 $m(A_{x,y}) > 0$）所成的集合。利用 Exer. 9 c)，证明 $m(X) = \sum_{y \in I(b)} m(A_{x,y})$；由此推出集合 $M_x$ 对每个 $x \in I(a)$ 都是可数的且非空；再证明每个集合 $N_y$ 都是可数的，并由此得出矛盾 $\text{Card}(X) = c$。

## 解答

由习题 9(a)，只需排除非零的弥散 $m$。反设存在此 $m$。对任一基数 $\le\mathfrak c$ 的子集 $B$，$m$ 的限制是弥散的，并由 $\delta$ 为原子，故 $m(B)=0$。特别对 $x<a$，$I(x)\cup\{x,a\}$ 测度为零。

用题设的 $b,f_z,A_{x,y}$。固定 $x<a$，当 $y$ 遍历 $I(b)$ 时，$A_{x,y}$ 两两不交且并为 $\{z:x<z<a\}$，其测度为 $m(X)$。因为 $|I(b)|=\mathfrak c$，可对这族应用习题 9(c)，得
$$
m(X)=\sum_{y\in I(b)}m(A_{x,y}) .
$$
于是每个 $M_x$ 非空，并由有限总量只能可数。

固定 $y$ 时，$A_{x,y}$ 随 $x$ 变化也两两不交：若某个 $z$ 同时落在两项内，则 $f_z$ 把两个不同的 $x\in I(z)$ 送到同一个 $y$，违背单射性。故 $N_y$ 至多可数，因为不交的正测度子集族至多可数。又每行 $M_x$ 非空，所以 $I(a)=\bigcup_{y\in I(b)}N_y$，其基数不超过 $\mathfrak c\cdot\aleph_0=\mathfrak c$（$\mathfrak c$ 至少可数无穷）。加回 $a$ 不改变此上界，与 $\beta$ 中 $\mathfrak c<\operatorname{Card}(X)$ 矛盾。

---
