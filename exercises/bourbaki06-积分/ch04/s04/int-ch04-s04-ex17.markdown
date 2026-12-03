## 题面

设 X 是 GT, I, §9, 习题 11 中定义的局部紧空间。

**a)** 设 H 是赋以紧收敛拓扑的局部凸空间 $\mathcal{C}(\mathrm{X};\mathbf{C})$ 的一个紧子集；试证：诸函数 $f \in H$ 在 X 上一致有界，且存在 $c \in X$，使得对每个 $x \geqslant c$，H 中所有函数都取常值。（用反证法论证；若 H 中函数在 X 上不一致有界，就会存在 X 的点的一个递增序列 $(x_{n})$，使得 $\sup(|\mathrm{H}(x_{n})|) \geqslant n$，其中 $|\mathrm{H}(x_{n})|$ 表示诸数 $|f(x_{n})|$（对 $f \in H$）所成之集；注意序列 $(x_{n})$ 在 X 中收敛。类似地，对每个 $x \in X$，设 $\delta(x)$ 是所有函数 $f \in H$ 在区间 $[x, \rightarrow[; \delta(x)$ 上的振幅的上确界；它有限且递减，因此存在 $d \in X$，使得 $\delta(x)$ 对 $x \geqslant d$ 取常值。为证这个常数 $\beta$ 为零，像前面那样用反证法，造出 X 的点的两个递增序列 $(s_{n}), (t_{n})$，满足 $s_{n} \leqslant t_{n} \leqslant s_{n+1} \leqslant t_{n+1}$，以及 H 中函数的一个序列 $(f_{n})$，满足 $|f_{n}(s_{n}) - f_{n}(t_{n})| \geqslant \beta/2$。

特别地，$\mathcal{C}(\mathrm{X};\mathbf{C})$ 是 $\mathcal{K}(\mathrm{X};\mathbf{C})$ 与 $C\cdot1$ 的直和。

**b)** 试证：在 X 上每个测度都有紧支集（对每个 $x \in X$，设 $f_x$ 是区间 $\leftarrow, x$ ] 的特征函数，它连续且具有紧支集；考虑 X 上的递增函数 $|\mu|(f_x)$）。

**c)** 由 a) 与 b) 推出：在 $\mathcal{M}(\mathrm{X};\mathbf{C}) = \mathcal{M}^{1}(\mathrm{X};\mathbf{C}) = \mathcal{C}'(\mathrm{X};\mathbf{C})$ 中，关于 $\mathcal{T}$（$\mathcal{C}(\mathrm{X};\mathbf{C})$ 的紧子集上一致收敛拓扑）的有界集，就是关于超强拓扑（Ch. III, §1, 习题 15）的有界集。试证：$\mathcal{C}'(\mathrm{X};\mathbf{C})$ 关于拓扑 $\mathcal{T}$ 不是拟完备的（考虑测度 $\varepsilon_{x}$，对 $x\in \mathrm{X}$）；由此推出，关于紧收敛拓扑，$\mathcal{C}(\mathrm{X};\mathbf{C})$ 既非桶式也非有界型（参见 TVS, III, §4, No. 2, 定理 1 的推论 4 及下面的习题 18）。

**d)** 试证：在 $\mathcal{K}(\mathrm{X};\mathbf{C})$ 上，拓扑 $\mathcal{T}_0$（诸 Banach 空间 $\mathcal{K}(\mathrm{X},\mathrm{K};\mathbf{C})$ 的拓扑的直接极限）等同于一致收敛拓扑，且赋此拓扑后 $\mathcal{K}(\mathrm{X};\mathbf{C})$ 是完备的。（设 V 是 $\mathcal{T}_0$ 的一个 0 的邻域；对每个 $x\in X$，设 $r_x$ 是最大的数 $>0$，使得 V 包含每个连续函数 $f$，其支集含于 $[ \leftarrow ,x]$ 且满足 $\| f\| \leqslant r_x$。试证 $r_x$ 在 X 中的下确界 $>0$，为此证明不可能存在 X 的点的递增序列 $(x_n)$，使得 $\lim_{n\to \infty}r_{x_n} = 0$。）

## 解答

---
