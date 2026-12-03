## 题面

**第 18 题** ¶

设 A 是局部整闭整环，K 是它的分式域，m 是它的极大理想，$k = \mathbf{A} / \mathfrak{m}$ 是它的剩余域。设 $\mathbf{K}'$ 是 $\mathbf{K}$ 的次数为 $n$ 的有限代数扩张，$\mathbf{A}'$ 是 $\mathbf{K}'$ 中包含 $\mathbf{A}$ 的子环，它在 $\mathbf{A}$ 上整且以 $\mathbf{K}'$ 为分式域，$\mathfrak{m}_i$（$1 \leqslant i \leqslant r$）是 $\mathbf{A}'$ 的诸极大理想。称理想 $\mathfrak{m}$ 在 $\mathbf{A}'$ 中是非分歧的，如果存在 $(w_i)_{1 \leqslant i \leqslant n}$，它构成 $\mathbf{K}'$ 在 $\mathbf{K}$ 上的一组基，由 $\mathbf{A}'$ 的元素组成，且其判别式 $D_{\mathbf{K}' / \mathbf{K}}(w_1, \ldots, w_n)$（《代数》第九章 §2）属于 $\mathbf{A} - \mathfrak{m}$。

**(a)** 证明：若 $\mathfrak{m}$ 在 $\mathbf{A}'$ 中非分歧，则 $\mathbf{K}'$ 是 $\mathbf{K}$ 的可分扩张，$\mathbf{A}'$ 是 $\mathbf{A}$ 在 $\mathbf{K}'$ 中的整闭包，并且是自由 $\mathbf{A}$ -模，它在 $\mathbf{A}$ 上的任何基都是 $\mathbf{K}'$ 在 $\mathbf{K}$ 上的基；$\mathfrak{mA}'$ 是 $\mathbf{A}'$ 的 Jacobson 根，而 $\mathbf{A}' / \mathfrak{mA}'$ 是 $k$ 上秩为 $n$ 的半单 $k$ -代数，它在 $k$ 上可分，且是诸域 $\mathbf{A}' / \mathfrak{m}_i'$ 的直合成。

**(b)** 设 $d_{i}$ 是 $A'/m_{i}'$ 在 $A/m$ 上的次数的可分部分。证明：若 $k$ 是无限的，则 $\sum_{i=1}^{r} d_{i} \leqslant n$（利用习题 17 (c)）；此外，下列条件等价：

（α）m 在 A' 中非分歧。

$(\beta)$ $\mathbf{A}'$ 是有限生成 A-模，且 $\mathbf{A}' / \mathfrak{mA}'$ 是半单 $k$ -代数并在 $k$ 上可分。

$(\gamma)\sum_{i=1}^{r}d_{i}\leqslant n.$

（为看出 $(\beta)$ 蕴涵 $(\gamma)$，注意，利用第二章 § 3 第 2 节命题 4 的推论 2，A-模 $A'$ 有一个生成系，其元素模 $mA'$ 的剩余类构成 $A'/mA'$ 在 $k$ 上的一组基；由此推出

$$
[ \mathbf {K} ^ {\prime}: \mathbf {K} ] \leqslant [ (\mathbf {A} ^ {\prime} / \mathsf {m A} ^ {\prime}): k ].
$$

为看出 $(\gamma)$ 蕴涵 $(\alpha)$，利用习题 17 (c) 证明：存在 $\mathbf{A}' / \mathfrak{mA}'$ 在 $k$ 上的一组基，由一个元素的诸幂 $\xi^i$（$\xi$ 为该元素，$0 \leqslant i \leqslant n - 1$）组成；若 $x \in \mathbf{A}'$ 是剩余类 $\xi$ 的一个元素，则推出 $\mathrm{D}_{\mathrm{K}' / \mathrm{K}}(1, x, \ldots, x^{n-1})$ 属于 $\mathbf{A} - \mathfrak{m}$。）给出一个例子，其中 $\mathbf{K}'$ 在 $\mathbf{K}, \mathbf{A}' / \mathfrak{mA}' = \mathbf{A} / \mathfrak{m}$ 上可分，而 $\mathbf{A}'$ 不是有限生成 A-模（参见习题 9 (c)）。

**(c)** 把 (b) 的结果推广到 $k$ 为有限的情形（在习题 16 的记号下，证明：若 $n$ 在 $B'$ 中非分歧，则 $m$ 在 $A'$ 中非分歧；利用 $B / n$ 是无限的这一事实，使用习题 16 (c)，从而得到一个元素 $z \in B'$，使得

$$
\mathrm{D} _ {\mathbf {K} ^ {\prime} (\mathbf {X}) / \mathbf {K} (\mathbf {X})} (1, z, \dots , z ^ {n - 1}) \in \mathrm{B} - n;
$$

证明可设 $z$ 是 $\mathbf{A}'[\mathbf{X}]$ 中的一个多项式，并且把上面的判别式表为 $\mathbf{X}$ 的多项式，便得到由 $n$ 个元素 $w_{i}$（$1 \leqslant i \leqslant n$）组成的一个组，属于 $\mathbf{A}'$，使得 $\mathrm{D}_{\mathrm{K}'/\mathrm{K}}(w_1, \ldots, w_n) \in \mathbf{A} - \mathfrak{m}$）。

## 解答

---
