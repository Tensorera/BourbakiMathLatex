## 题面

**第 5 题** ¶

设 A 为 Noether 局部环，M 为有限生成 A-模，$\mathbf{x} = (x_{1},\ldots ,x_{n})$ 为 $\mathfrak{m}_{\mathrm{A}}$ 中元素组成的一个序列，它生成一个理想 $\mathfrak{x}$；假设 A-模 M/xM 有有限长度（这蕴含 $n\geqslant \dim (\mathrm{M})$ ）。用 $\mathrm{gr(A)}$ 与 $\mathrm{gr(M)}$ 表示 A 与 M 关于 x-adic 拓扑的伴随分次环，用 $\xi_{i}$ （ $1\leqslant i\leqslant n$ ）表示 $x_{i}$ 在 $\mathfrak{x} / \mathfrak{x}^{2}$ 中的像，用 $\xi$ 表示序列 $(\xi_1,\dots ,\xi_n)$ 。

**a)** 对 $p \in \mathbf{Z}$ ，令 $\mathrm{F}^p\mathbf{K}_i(\mathbf{x},\mathrm{M}) = \mathbf{K}_i(\mathbf{x},\mathfrak{x}^{p - i}\mathrm{M})$ （约定 $\mathfrak{x}^s = A$ ，对 $s \leqslant 0$ ）。证明 $\mathrm{F}^p\mathbf{K}_{\bullet}(\mathbf{x},\mathrm{M})$ 是 $\mathbf{K}_{\bullet}(\mathbf{x},\mathrm{M})$ 的一个子复形，且复形 $\bigoplus_{n}\mathrm{F}^p\mathbf{K}_{\bullet}(\mathbf{x},\mathrm{M}) / \mathrm{F}^{p + 1}\mathbf{K}_{\bullet}(\mathbf{x},\mathrm{M})$ 等同于 $\mathbf{K}_{\bullet}^{\mathrm{gr}(A)}(\boldsymbol {\xi},\mathrm{gr}(M))$ 。

**b)** 对每个使 H(C) 具有有限长度的 A-模复形 C，令 $\chi(C) = \sum_{i}(-1)^{i}\lg(\mathrm{H}_{i}(C))$ 。证明存在一个整数 $p_0$ ，使得复形 $\mathrm{F}^{p}\mathbf{K}_{\bullet}(\mathbf{x},\mathrm{M}) / \mathrm{F}^{p + 1}\mathbf{K}_{\bullet}(\mathbf{x},\mathrm{M})$ 的同调为零（对 $p\geqslant p_0$ ）；由此导出等式

$$
\chi \left(\mathbf {K} _ {\bullet} ^ {\operatorname{gr} (\mathrm{A})} (\boldsymbol {\xi}, \operatorname{gr} (\mathrm{M}))\right) = \chi \left(\mathbf {K} _ {\bullet} (\mathrm{x}, \mathrm{M}) / \mathrm{F} ^ {p} \mathbf {K} _ {\bullet} (\mathrm{x}, \mathrm{M})\right) = \sum (- 1) ^ {i} \binom {n} {i} \lg (\mathrm{M} / x ^ {p - i} \mathrm{M})
$$

对 $p \geqslant p_0$ 成立。

**c)** 证明上列表达式当 $n > \dim(\mathrm{M})$ 时为零，且等于 $e_{\mathfrak{x}}(\mathrm{M})$ （当 $n = \dim(\mathrm{M})$ 时）。

**d)** 设 $h \geqslant 0$ 且 $p \geqslant p_{0}$；证明从 $\mathrm{F}^{p}\mathbf{K}_{\bullet}(\mathbf{x},\mathrm{M})$ 到 $\mathrm{F}^{p+h}\mathbf{K}_{\bullet}(\mathbf{x},\mathrm{M})$ 的典范单射是一个同调同构。由此推出 $\mathrm{H}_{i}(\mathrm{F}^{p}\mathbf{K}_{\bullet}(\mathbf{x},\mathrm{M}))$ 对 x-adic 拓扑是离散的。进而证明这个模的由映射 $\mathrm{H}_{i}(\mathrm{F}^{p+h}\mathbf{K}_{\bullet}(\mathbf{x},\mathrm{M})) \to \mathrm{H}_{i}(\mathrm{F}^{p}\mathbf{K}_{\bullet}(\mathbf{x},\mathrm{M}))$ 的像所定义的滤链是 x-好的，并由此推出 $\mathrm{F}^{p}\mathbf{K}_{\bullet}(\mathbf{x},\mathrm{M})$ 的同调为零。最后推出 $\chi(\mathbf{K}_{\bullet}(\mathbf{x},\mathrm{M}))$ 当 $n > \dim(\mathrm{M})$ 时为零，且等于 $e_{\mathfrak{x}}(\mathrm{M})$ （当 $n = \dim(\mathrm{M})$ 时）。

## 解答

---
