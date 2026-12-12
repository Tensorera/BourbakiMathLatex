## 题面

设 $\mathbf{E}$ 是直和空间 $\mathbf{R}^{(\mathbf{N})}$ ，赋以 $\mathbf{R}^{\mathbf{N}}$ 上乘积拓扑所诱导的拓扑。证明：双线性型 $((x_n), (y_n)) \mapsto \sum_{n=0}^{\infty} x_n y_n$ （在 $\mathbf{E} \times \mathbf{E}$ 上）是分别连续的，但对每个集 $\mathfrak{S}$ （由 $\mathbf{E}$ 的有界子集组成，且至少含有一个无穷维有界集），这个双线性型都不是 $\mathfrak{S}$ -亚连续的。

## 解答

固定 $x$ 或 $y$ 后，和式只含有限个相应坐标，故每一切片连续。设 $M\in\mathfrak S$ 的线性张成无限维。如果对 $M$ 亚连续，则有一个 $F=E$ 的零邻域 $V$，使 $|u(x,y)|\le1$ 对 $x\in M,y\in V$ 成立。$V$ 包含一个只控制有限坐标集 $J$ 的积型零邻域。对 $n\notin J$，整条轴 $\mathbf R e_n$ 包含于此邻域。这迫使对所有 $x\in M$ 有 $x_n=u(x,e_n)=0$，否则伸缩 $e_n$ 会使配对任意大。因此 $M$ 落在有限维坐标子空间内，矛盾。

---
