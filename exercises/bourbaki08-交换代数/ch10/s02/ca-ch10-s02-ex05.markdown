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

**a)** Koszul 微分的每项乘一个 $x_j$，把 $\mathfrak x^{p-i}M$ 送入 $\mathfrak x^{p-i+1}M$；这正是下一链次数的子模。取相邻两层的商，乘 $x_j$ 变为乘初始式 $\xi_j$，并且第 $i$ 个外幂生成元具有分次 $i$。所以直和分次复形就是所述 Koszul 复形。

**b)** 伴随分次环、模为有限生成；分次 Koszul 同调被各 $\xi_i$ 杀掉（Koszul 显式链同伦），故被整个分次正阶理想杀掉。作为有限生成分次模，它只在有限个分次非零，且每一项有有限长度（来自 $M/\mathfrak xM$ 的有限长度）。取 $p_0$ 大于出现的分次，并至少为 $n$。有限截断的逐层 Euler 特征相加，给前两个 $\chi$ 相等；截断各链项为 $\binom ni$ 份 $M/\mathfrak x^{p-i}M$，按链项求长度的交替和即末式。

**c)** 对充分大的 $p$，$p\mapsto\ell(M/\mathfrak x^p M)$ 是次数 $d=\dim M$ 的 Hilbert–Samuel 多项式，首系数 $e_\mathfrak x(M)/d!$。上式是其 $n$ 阶后向有限差分。$n>d$ 时为零，$n=d$ 时为首系数乘 $d!$。

**d)** 自然包含的方向为 $F^{p+h}\hookrightarrow F^p$。逐层商在 $p\ge p_0$ 时正合，由长正合列得到所有这些包含都是同调同构。Koszul 的乘 $x_j$ 同伦也限制到 $F^p$，因加一个外幂指标只把所需的 $\mathfrak x$ 次数界减一，故 $H_i(F^p)$ 被 $\mathfrak x$ 杀掉，拓扑离散。对 $p\ge n$，$F^{p+h}_i=\mathfrak x^h F_i^p$。用 Artin–Rees，$Z_i(F^p)\cap \mathfrak x^hF_i^p$ 的滤链是 $\mathfrak x$-好的，取到同调的像仍是好滤链。其各项又因同调同构都等于 $H_i(F^p)$。够大的层因此满足 $H_i(F^p)=\mathfrak x H_i(F^p)=0$。于是 $K\to K/F^p$ 同调同构，最后结论由 b)、c) 得出。

---
