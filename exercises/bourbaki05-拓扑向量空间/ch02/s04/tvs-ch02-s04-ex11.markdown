## 题面

设 $\mathbf{I}$ 是一个无穷不可数集。在向量空间 $\mathrm{E} = \mathbf{R}^{(I)}$ 上，证明：最细局部凸拓扑不同于拓扑 $\mathcal{T}_0$（定义见 $\mathbf{I}$, 第 24 页, 习题 14）；为此证明：由点 $x = (\xi_{i})_{i\in I} \in \mathrm{E}$（满足 $|\sum_{i\in I} \xi_i| < 1$）所成之集在 $\mathcal{T}$ 中是开的，但在 $\mathcal{T}_0$ 中不是。

## 解答

线性型 $x\mapsto\sum_i\xi_i$ 的绝对值是半范数，在最细局部凸拓扑上连续，故题给集合开。若它含一个 $\mathcal T_0$ 零邻域，则含盒集 $\{x:|\xi_i|<\varepsilon_i\ \forall i\}$，其中每个 $\varepsilon_i>0$。由于 $I$ 不可数，至少有一个整数 $m\ge1$ 使 $\{i:\varepsilon_i\ge1/m\}$ 无限（否则其可数并可数）。从中取多于 $2m$ 个坐标，各赋值 $1/(2m)$，其余为零。所得向量在盒中而坐标和超过 $1$，矛盾。同一论证若原书读为 $\sum_i|\xi_i|<1$ 也适用。

---
