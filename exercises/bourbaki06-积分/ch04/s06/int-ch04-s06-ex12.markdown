## 题面

设 $h$ 是数值函数 $\geqslant 0$，使得 $h$ 与 $h^2$ 可积；设 $I_h$ 是可测数值函数 $f$（满足 $|f| \leqslant h$）组成的集。证明映射 $(f, g) \mapsto fg$（$I_h \times I_h$ 到 $\mathcal{L}^1$ 中的）对平均收敛拓扑连续（在 $I_h$ 上与 $\mathcal{L}^1$ 上）。

## 解答

对 $f,f_0,g,g_0$ 都在 $I_h$ 时，
$$
|fg-f_0g_0|\le h\bigl(|f-f_0|+|g-g_0|\bigr).
$$
在 $\{h\le M\}$ 上其积分至多为 $M(N_1(f-f_0)+N_1(g-g_0))$，在 $\{h>M\}$ 上至多为 $4\int_{\{h>M\}}h^2$。给定误差，先取足够大的 $M$，再取足够小的两个 $L^1$ 邻域，即证连续性。乘积确属 $\mathcal L^1$，因为 $|fg|\le h^2$。

---
