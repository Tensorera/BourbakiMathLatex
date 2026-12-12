## 题面

设 $\mathbf{X}$ 是一个 Hausdorff 拓扑空间，$\mathbf{V}$ 是一个维数 $n$ 有限的向量子空间，含于空间 $\mathcal{C}(\mathbf{X};\mathbf{R})$ 内。

**a)** 证明：存在 $n$ 个两两不相交的开集 $\mathrm{U}_i$（$1 \leqslant i \leqslant n$），位于 $\mathbf{X}$ 中，使得若有函数 $f \in \mathbf{V}$ 在每个 $\mathrm{U}_i$ 内都恒等于零，则它在 $\mathbf{X}$ 中也恒等于零（利用 A, II, § 7.5, cor. 3）。

**b)** 设 $x_{i} \in \mathbf{U}_{i}$（$1 \leqslant i \leqslant n$）。由 a) 推出：存在一个常数 $c > 0$，使得对每个函数 $f \in \mathbf{V}$，有

$$
\sup _ {x \in \mathrm{X}} | f (x) | \leqslant c \sum_ {i = 1} ^ {n} | f (x _ {i}) |.
$$

## 解答

**a)** 点值线性型在 $V^*$ 中张成整个对偶，否则存在一个非零 $f\in V$ 在每点取值零。选取独立的 $n$ 个点值，在这些不同点的两两不交邻域内缩小，使任取 $x_i\in U_i$ 时相对于固定基的点值行列式仍非零。这可由行列式对点组的连续性做到，并证明 a) 的结论。

**b)** 若 $V$ 中函数都有界，选定 $x_i\in U_i$ 后，点值映射 $V\to\mathbf R^n$ 是线性同构。令 $g_i$ 为相应的插值基，则 $f=\sum_i f(x_i)g_i$，故可取 $c=\max_i\|g_i\|_\infty$（若 $n=0$ 任取正 $c$）。题面只有 Hausdorff 假设时，b) 按字面有反例：$X=\mathbf R$，$V$ 由恒等函数生成，此函数的全空间上确界无穷大。对固定紧子集 $K\subset X$ 的上确界总可按同一证明估计。

---
