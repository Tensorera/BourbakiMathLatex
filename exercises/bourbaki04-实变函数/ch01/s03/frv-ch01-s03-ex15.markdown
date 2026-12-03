## 题面

¶ 设 I 是 $\mathbf{R}$ 中的开区间，$\mathbf{f}$ 是定义在 I 上且连续的向量函数；假设存在 $n$ 个定义在 I 上的向量函数 $\mathbf{g}_i$（$1 \leqslant i \leqslant n$），使得 $x$ 的函数

$$
\frac {1}{h ^ {n}} \left(\mathbf {f} (x + h) - \mathbf {f} (x) - \sum_ {p = 1} ^ {n} \frac {h ^ {p}}{p !} \mathbf {g} _ {p} (x)\right)
$$

当 h 趋于 0 时在含于 I 的每个紧区间上一致趋于 0。

a) 我们令 $\mathbf{f}_p(x,h) = \Delta^p\mathbf{f}(x;h,h,\ldots ,h)$（I, p.~40, 习题 6）。证明：对 $1\leqslant p\leqslant n$，$(1 / h^{p})\mathbf{f}_{p}(x,h)$ 在 I 的每个紧子区间上一致趋于 $\mathbf{g}_p(x)$（当 $h$ 趋于 0 时），并且诸 $\mathbf{g}_p$ 在 I 上连续（依次对 $p = n$、$p = n - 1$ 等证明这一点）

b) 由此推出 $\mathbf{f}$ 具有连续的 $n^{th}$ 阶导数，并且 $\mathbf{f}^{(p)} = \mathbf{g}_p$ 对 $1 \leqslant p \leqslant n$ 成立（把关系 $\mathbf{f}_{p+1}(x, h) = \mathbf{f}(x + h, h) - \mathbf{f}_p(x, h)$ 考虑在内）。

## 解答

---
