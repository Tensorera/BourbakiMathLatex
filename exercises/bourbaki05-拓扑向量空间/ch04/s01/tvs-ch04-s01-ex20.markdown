## 题面

设 $\mathbf{E}$ 是一个 Hausdorff 局部凸空间，$\mathbf{E}'$ 是它的对偶。

**a)** 设 M 是 E 的一个闭向量子空间。拓扑 $\tau(\mathbf{M}, \mathbf{E}'/\mathbf{M}^{\circ})$ 与 $\tau(\mathbf{E}, \mathbf{E}')$ 在 M 上诱导的拓扑相同，当且仅当 $E'/M^{\circ}$ 中每个对于弱拓扑 $\sigma(\mathrm{E}'/\mathrm{M}^{\circ}, \mathrm{M})$ 紧的凸均衡集，都是某个凸均衡且对于 $\sigma(\mathrm{E}', \mathrm{E})$ 紧的子集（属于 $E'$）的典范像（参看 V, 第 73 页, 习题 15）。

**b)** 设 N 是 E 的一个稠密向量子空间。若 E 的拓扑在 N 上诱导的拓扑与 $\tau(\mathrm{N}, \mathrm{E}')$ 相同，证明 E 的拓扑与 $\tau(\mathrm{E}, \mathrm{E}')$ 相同。

## 解答

**(a)** 写 $q:E'\to M'$ 为限制映射，由 Hahn–Banach 满射，且对相应弱拓扑连续。由 Mackey 拓扑的定义，$\tau(E,E')$ 限制在 $M$ 上由 $p_{q(K)}$ 生成，其中 $K\subset E'$ 遍历绝对凸弱紧集。其像也是绝对凸弱紧集，故该限制不比 $\tau(M,M')$ 细。若题中提升性质成立，则每个定义 $\tau(M,M')$ 的半范数都在限制拓扑下连续，因此相等。反之若相等，对任一绝对凸弱紧 $D\subset M'$，可找到绝对凸弱紧 $K\subset E'$ 使 $p_D\le p_{q(K)}$（把有限组半范数用各自倍数圆盘的和替代）。双极定理给 $D\subset q(K)$。于是 $K\cap q^{-1}(D)$ 绝对凸弱紧，而且像恰是 $D$。

**(b)** 对任一绝对凸 $\sigma(E',E)$ 紧集 $K$，它也是 $\sigma(E',N)$ 紧集。故 $p_K|_N$ 在给定的子空间拓扑下连续，可以用一个 $E$ 上的原连续半范数 $q$ 控制。给 $x\in E$，取 $x_i\in N$ 原拓扑趋于 $x$，则对每个 $u\in K$，$|u(x)|=\lim_i|u(x_i)|\le q(x)$。取上确界给 $p_K(x)\le q(x)$。由此每个 Mackey 半范数原来就连续，而原拓扑总不比 Mackey 拓扑细，故相等。

---
