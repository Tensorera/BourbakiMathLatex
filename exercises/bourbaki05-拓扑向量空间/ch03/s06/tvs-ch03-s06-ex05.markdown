## 题面

设 $(\mathrm{C}^{(m)})_{m\geqslant 0}$ 是筛 $\mathrm{C}^{(m)} = (\mathrm{C}_n^{(m)},p_n^{(m)})_{n\geqslant 0}$ 的一个序列。对每个 $n\geqslant 0$ ，令

$$
\mathrm{D} _ {n} = \mathrm{C} _ {n} ^ {(0)} \times \mathrm{C} _ {n - 1} ^ {(1)} \times \dots \times \mathrm{C} _ {0} ^ {(n)} \times \prod_ {m = n + 1} ^ {\infty} \left\{a _ {m} \right\},
$$

其中 $a_{m} = 0$ （对一切 $m\geqslant 0$ ）；映射 $p_n:\mathrm{D}_{n + 1}\to \mathrm{D}_n$ 取为等于

$$
p _ {n} ^ {(0)} \times p _ {n - 1} ^ {(1)} \times \dots \times p _ {0} ^ {(n)} \times q ^ {(n + 1)} \times \prod_ {m = n + 2} ^ {\infty} \mathrm{id} _ {m}
$$

其中 $q^{(n + 1)}$ 是从 $C_0^{(n + 1)}$ 到 $\{0\}$ 上的唯一映射，$\mathrm{id}_m$ 是 $\{a_m\}$ 的恒等映射。那么 $(\mathrm{D}_n, p_n)$ 是一个筛。

设 $(\mathrm{E}^{(m)})_{m\geqslant 0}$ 是 Hausdorff 局部凸空间的一个序列；我们假设对每个 $m$ 存在一个穷竭 $(\mathrm{C}_n^{(m)},p_n^{(m)},\phi_n^{(m)})_{n\geqslant 0}$ （$\mathrm{E}^{(m)}$ 的）。考虑 Hausdorff 局部凸空间 $\mathrm{E} = \prod \mathrm{E}^{(m)}$ ，且对每个 $n$ ，令

$$
\phi_ {n} = \phi_ {n} ^ {(0)} \times \phi_ {n - 1} ^ {(1)} \times \dots \times \phi_ {0} ^ {(n)} \times \prod_ {m = n + 1} ^ {\infty} \psi_ {m}
$$

其中 $\psi_{m}$ 是从 $\{a_m\}$ 到 $\mathrm{E}^{(m)}$ 的凸均衡子集所成之集中的映射，使得 $\psi_{n}(a_{m}) = \mathrm{E}^{(m)}$ 。证明 $(\mathrm{D}_n,p_n,\phi_n)$ 是乘积空间 E 上的一个穷竭。

## 解答

$D_n$ 只是有限个可数集的积再乘各单元素集，故可数。各 $p_n^{(m)}$、$q^{(n+1)}$ 及其余恒等映射均满射，故题给 $p_n$ 满射，这验证筛的定义。

第零层的第一坐标圆盘覆盖 $E^{(0)}$，其余坐标没有约束，故全积满足 E1)。固定第 $n$ 层的节点后，下一层在 $m\le n$ 的坐标上从相应子节点覆盖原坐标圆盘，在新出现的 $m=n+1$ 坐标上由该坐标第零层覆盖整个 $E^{(n+1)}$，其余仍无约束。有限多个这些选择可同时做，故 E2) 成立。

给定积筛的一条分支，每个 $m$ 从第 $m$ 层起形成第 $m$ 个因子的原筛中的一条分支。记该因子 E3) 提供的界为 $\rho^{(m)}_j$，$j\ge0$。在积的第 $k$ 层取
$$
\rho_k=\min_{0\le m\le k}\rho^{(m)}_{k-m}>0.
$$
给定题中要求的 $x_k,\lambda_k$，固定一个坐标 $m$。当 $k\ge m$，第 $m$ 坐标落在该因子分支的第 $k-m$ 个圆盘，且 $\lambda_k$ 不超过相应界。故第 $m$ 坐标的级数尾部按该因子的 E3) 收敛。再加有限个前项，整个坐标级数收敛。逐坐标收敛即积拓扑收敛，这就验证 E3)。

---
