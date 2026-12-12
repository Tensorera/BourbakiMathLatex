## 题面

¶ 设 $\overline{\mathbf{R}}$ 带有右拓扑（第一章，§ 1，习题 2）。一个映射 $f$ （拓扑空间 $\mathbf{X}$ 到 $\overline{\mathbf{R}}$ 中的）在这个拓扑下连续，当且仅当 $f$ 在 $\mathbf{X}$ 的每一点处有相对极小。若 $\mathbf{X} = \mathbf{R}$ （带通常拓扑），试证：集合 $f(\mathbf{X})$ 于是是可数的。[设结论不真，且区间 $[\alpha, \beta] \cap f(\mathbf{X})$ 不可数；对每个 $y \in [\alpha, \beta]$ ，令 $\mathbf{U}(y) = \overline{f}([y, +\infty])$ ；$\mathbf{U}(y)$ 是 $\mathbf{R}$ 中的开子集。设 $(\mathbf{I}_n)$ 是 $\mathbf{U}(\beta)$ 的连通分支的（有限或无穷）序列，对每个 $n$ 令 $x_n$ 为 $\mathbf{I}_n$ 的一个点；对每个 $y \in [\alpha, \beta]$ ，令 $g_n(y)$ （相应地 $h_n(y)$ ）为 $\mathbf{U}(y)$ 的包含 $x_n$ 的那个连通分支的左（相应地右）端点。试证：对至少一个 $n$ 的值，函数 $g_n, h_n$ 之一必在 $[\alpha, \beta]$ 中取不可数无穷多个不同的值；然后用 § 5 习题 8]。

## 解答

右拓扑的基为各闭上射线 $[t,+\infty]$。若 $f$ 对此拓扑连续，$f^{-1}([f(x),+\infty])$ 是 $x$ 的邻域，故 $x$ 是局部极小点。反过来，若每一点都是局部极小点，则每个此类上射线的原像是其各点的邻域，因而开。

取 $\mathbf R$ 的可数基 $\mathcal B$。每个 $x$ 都有 $B\in\mathcal B$ 包含 $x$ 且 $f|_B\ge f(x)$，故 $f(x)=\inf f(B)$。于是 $f(\mathbf R)$ 包含于可数集合 $\{\inf f(B): B\in\mathcal B,\ B\ne\varnothing\}$。这一论证亦适用于任意第二可数定义域。

---
