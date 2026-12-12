## 题面

¶ 设 I 是 $\mathbf{R}$ 中的开区间，$\mathbf{f}$ 是定义在 I 上且连续的向量函数；假设存在 $n$ 个定义在 I 上的向量函数 $\mathbf{g}_i$（$1 \leqslant i \leqslant n$），使得 $x$ 的函数

$$
\frac {1}{h ^ {n}} \left(\mathbf {f} (x + h) - \mathbf {f} (x) - \sum_ {p = 1} ^ {n} \frac {h ^ {p}}{p !} \mathbf {g} _ {p} (x)\right)
$$

当 h 趋于 0 时在含于 I 的每个紧区间上一致趋于 0。

a) 我们令 $\mathbf{f}_p(x,h) = \Delta^p\mathbf{f}(x;h,h,\ldots ,h)$（I, p.~40, 习题 6）。证明：对 $1\leqslant p\leqslant n$，$(1 / h^{p})\mathbf{f}_{p}(x,h)$ 在 I 的每个紧子区间上一致趋于 $\mathbf{g}_p(x)$（当 $h$ 趋于 0 时），并且诸 $\mathbf{g}_p$ 在 I 上连续（依次对 $p = n$、$p = n - 1$ 等证明这一点）

b) 由此推出 $\mathbf{f}$ 具有连续的 $n^{th}$ 阶导数，并且 $\mathbf{f}^{(p)} = \mathbf{g}_p$ 对 $1 \leqslant p \leqslant n$ 成立（把关系 $\mathbf{f}_{p+1}(x, h) = \mathbf{f}(x + h, h) - \mathbf{f}_p(x, h)$ 考虑在内）。

## 解答

记 $g_0=f$，把题设写成 $f(x+h)=\sum_{j=0}^n g_j(x)h^j/j!+o(h^n)$，余项在紧子区间上一致。

**a)** 在公式 $\Delta_h^pf(x)=\sum_{j=0}^p(-1)^{p-j}\binom pj f(x+jh)$ 中，对每一项在同一个 $x$ 处作展开。对 $j$ 的 $q$ 次幂取这一差分，若 $q<p$ 则为零，若 $q=p$ 则为 $p!$。先取 $p=n$，故 $\Delta_h^nf/h^n$ 一致趋于 $g_n$，后者由连续函数的一致极限而连续。对 $p$ 自上而下重复，$q>p$ 的其它项带因子 $h^{q-p}$，且 $g_q$ 已连续，在紧区间上一致有界，故都趋零。于是各极限和连续性均成立。

**b)** 可直接比较相邻基点的两个展开。对任一固定 $c$，把 $f(x+(1+c)h)$ 分别在 $x+h$ 与 $x$ 展开，得到
$$
\sum_{j=0}^n\frac{c^jh^j}{j!}g_j(x+h)
=\sum_{j=0}^n\frac{(1+c)^j h^j}{j!}g_j(x)+o(h^n).
$$
取 $n+1$ 个互异 $c$，用固定可逆的 Vandermonde 矩阵比较两边关于 $c$ 的系数（每个误差仍为 $o(h^n)$）。第 $p$ 次系数给
$$
g_p(x+h)=\sum_{j=p}^n\frac{h^{j-p}}{(j-p)!}g_j(x)+o(h^{n-p}).
$$
若 $p<n$，取一次差商即得 $g_p'=g_{p+1}$。由于 $g_0=f$，连同 a) 的连续性便得全部结论。这个比较只用有限线性组合，无须先构造任何向量积分。

---
