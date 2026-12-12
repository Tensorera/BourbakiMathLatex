## 题面

设 $\mathbf{f}$ 是定义在开区间 $\mathrm{I} \subset \mathbf{R}$ 上、取值于一个赋范空间 $\mathrm{E}$（在 $\mathbf{R}$ 上）中的连续向量函数，并且在 $\mathrm{I}$ 的每一点处都有右导数。

a) 证明满足如下条件的点 $x \in \mathrm{I}$ 所成的集——$\mathbf{f}_d'$ 在 $x$ 的一个邻域上有界——是 $\mathrm{I}$ 中的稠密开集（利用 Gen.~Top., IX, p.~194 的定理 2）。

b) 证明 I 中使 $\mathbf{f}_d^{\prime}$ 连续的点所成的集是 I 的一个瘦子集的余集（参见~Gen.~Top., IX, p.~255, 习题 21）。

## 解答

可取连续的正函数 $h_n(x)\to0$ 使 $x+h_n(x)\in I$，例如右端点 $b<\infty$ 时取 $\min(1/n,(b-x)/2)$，无穷时取 $1/n$。于是连续向量函数 $u_n(x)=(f(x+h_n(x))-f(x))/h_n(x)$ 逐点趋于 $g=f'_d$。

**a)** 闭集 $F_m=\bigcap_n\{\|u_n\|\le m\}$ 覆盖 $I$，因为每个点处序列收敛。在任给开子区间应用 Baire，某个 $F_m$ 包含非空小开区间，且 $\|g\|\le m$ 于其中。$g$ 局部有界的点集定义上是开集，故稠密开。

**b)** 给 $\varepsilon>0$，闭集 $F_N^\varepsilon=\bigcap_{m,n\ge N}\{\|u_m-u_n\|\le\varepsilon\}$ 覆盖 $I$。在任意开区间内，由 Baire 某个 $F_N^\varepsilon$ 有一小开区间，在其上令 $m\to\infty$ 得 $\|g-u_N\|\le\varepsilon$。再由 $u_N$ 连续缩小区间，使 $g$ 的振幅至多 $3\varepsilon$。因此振幅小于任一正数的点集稠密且开。连续点集是这些集合对一列趋零正数的交，故其补瘦。

---
