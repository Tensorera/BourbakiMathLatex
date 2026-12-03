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

---
