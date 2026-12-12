## 题面

\* 设 $(\mathbf{X}_i)_{1\leqslant i\leqslant n}$ 是一个有限集合族。对于每个子集 $\mathbf{H}$ 索引集的 $[1,n]$ 让

$$
\mathrm{P} _ {\mathrm{H}} = \bigcup_ {i \in \mathrm{H}} \mathrm{X} _ {i} \quad \text { 且 } \quad \mathrm{Q} _ {\mathrm{H}} = \bigcap_ {i \in \mathrm{H}} \mathrm{X} _ {i}.
$$

让 $\mathfrak{F}_k$ 为以下集合的子集 $[1, n]$ 其具有 $k$ 元素。证明

$$
\bigcup_ {\mathbf {H} \in \mathfrak {F} _ {k}} Q _ {\mathbf {H}} \supset \bigcap_ {\mathbf {H} \in \mathfrak {F} _ {k}} P _ {\mathbf {H}} \quad \text { 若 } \quad k \leqslant \frac {1}{2} (n + 1),
$$

以及

$$
\bigcup_ {\mathbf {H} \in \mathfrak {F} _ {k}} \mathrm{Q} _ {\mathbf {H}} \subset \bigcap_ {\mathbf {H} \in \mathfrak {F} _ {k}} \mathrm{P} _ {\mathbf {H}} \quad \text { 若 } \quad k \geqslant \frac {1}{2} (n + 1). *
$$

## 解答

对任意对象 $x$，令 $J_x=\{i\in[1,n]:x\in X_i\}$，$m=|J_x|$。当 $1\le k\le n$ 时，$x$ 属于左边的并当且仅当 $J_x$ 含有一个 $k$ 元子集，即 $m\ge k$。$x$ 属于右边的交当且仅当每个 $k$ 元子集与 $J_x$ 相交，即 $n-m<k$，也即 $m\ge n-k+1$。因此若 $2k\le n+1$，右边的条件更强，若 $2k\ge n+1$，左边的条件更强，正好得到两个包含。若允许 $k=0$，在固定的公共底集内 $\bigcap_{\varnothing}X_i$ 取整个底集，$\bigcup_{\varnothing}X_i=\varnothing$，第一包含仍成立。

---
