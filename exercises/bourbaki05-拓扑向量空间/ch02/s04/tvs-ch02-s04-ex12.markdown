## 题面

设 $\mathbf{E}$ 是带可数基 $(e_n)$ 的向量空间。设 $\mathbf{V}$ 是诸 $e_n$ 所成之集的均衡凸包，$\mathbf{W}$ 是由点

$$
a _ {n} = e _ {n} + (n - 1) e _ {1} \quad (n \geqslant 1).
$$

设 $T_{1}$（相应地 $T_{2}$）是 E 上以诸 $\lambda V$（相应地 $\lambda W$）（$\lambda > 0$）为 0 的基本邻域系的局部凸拓扑。证明：$T_{1}$ 与 $T_{2}$ 都是 Hausdorff 的，但 $T_{1}$ 与 $T_{2}$ 在 E 上局部凸拓扑之集中的下确界不是 Hausdorff 的（参见 II, 第 80 页, 习题 26）。

## 解答

依原书，$W$ 是诸 $a_n$ 的均衡凸包。$(a_n)$ 和 $(e_n)$ 都是 Hamel 基，因为 $a_1=e_1$ 且 $e_n=a_n-(n-1)a_1$。对基坐标的绝对值求和，分别给出以 $V,W$ 为闭单位球的范数，所以 $T_1,T_2$ 都 Hausdorff。

对 $n\to\infty$，$e_n/n\to0$ 于 $T_1$，而
$$
e_n/n=a_n/n-(1-1/n)e_1\longrightarrow -e_1
$$
于 $T_2$。在任何同时粗于两者的拓扑中，此列同时趋于 $0$ 与 $-e_1$，该拓扑不可能 Hausdorff，特别其局部凸下确界也不 Hausdorff。

---
