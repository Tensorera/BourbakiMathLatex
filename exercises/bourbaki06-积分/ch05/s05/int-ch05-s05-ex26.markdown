## 题面

设 $\mu_1, \ldots, \mu_m$ 为局部紧空间 $T$ 上有限个测度，它们可写成形式 $\mu_k = f_k \cdot \mu$，其中 $\mu$ 是一个测度 $\geqslant 0$ 且 $|f_k| \leqslant 1$（No. 9）。

**a)** 设 $\Phi$ 为定义在 $\mathbf{R}^m$ 上且正齐次的函数所成之集，且使 $u(f_1, \ldots, f_m)$ 是局部 $\mu$ -可积的（对每个函数 $u \in \Phi$）。证明：若函数序列 $(u_n)$（属于 $\Phi$）在 $\mathbf{R}^m$ 的每个紧子集上一致收敛于一个函数 $u$，则 $u(\mu_1, \ldots, \mu_m)$ 是测度序列 $u_n(\mu_1, \ldots, \mu_m)$ 在 $\mathcal{M}(\mathrm{T})$ 的拟强拓扑下的极限（Ch. III, §1, 习题 8）。

**b)** 假设 $u \in \Phi$ 在 $\mathbf{R}^m$ 上连续。证明映射

$$
(\mu_ {1}, \dots , \mu_ {m}) \mapsto u (\mu_ {1}, \dots , \mu_ {m})
$$

把 $(\mathcal{M}(\mathrm{T}))^m$ 映入 $\mathcal{M}(\mathrm{T})$ 的这一映射对拟强拓扑连续（先考察 $u$ 为 Lipschitz 函数的情形；然后利用 $a$ ) 与 Stone--Weierstrass 定理）。

**c)** 假设 $u$ 在 $\mathbf{R}^m$ 上连续。设 $g$ 为 $\mathcal{H}(\mathrm{T})$ 中任一函数，$K$ 为其支集。对每个 $\varepsilon > 0$，证明存在一个由相对紧集组成的有限开覆盖 $(A_i)$（它覆盖 $K$），使得对每个有限开覆盖 $(B_j)$（它覆盖 $K$ 且比 $(A_i)$ 更细），以及对连续映射 $(h_j)$（从 $T$ 到 {}0,1{}）的每个族——其中 $h_j$ 的支集含于 $B_j$，且 $\sum_{j} h_j(t) = 1$ 在 $K$ 上成立——都有

$$
\left| \int g \cdot u (f _ {1}, \dots , f _ {m}) d \mu - \sum_ {j} u \left(\int g h _ {j} f _ {1} d \mu , \dots , \int g h _ {j} f _ {m} d \mu\right) \right| \leqslant \varepsilon
$$

（先考察 $u$ 为 Lipschitz 函数且诸 $f_k$ 连续的情形，然后过渡到 $u$ 为 Lipschitz 函数且诸 $f_k$ 局部可积的情形，最后利用 Stone--Weierstrass 定理处理一般情形）。

**d)** 在 $\mathbf{R}^2$ 中，设 $u(x_1, x_2)$ 为正齐次函数，它等于 $\sqrt{x_1^2 + x_2^2}$（当 $x_1 / x_2$ 为无理数时），在相反情形等于 0。设 $\mu$ 为 $\mathrm{T} = [0, 1]$ 上的 Lebesgue 测度，并设 $\nu$ 为 $\mathrm{T}$ 上由 $d\nu(t) = t d\mu(t)$ 定义的测度。证明：若 $g$ 是一个连续且 $\geqslant 0$ 的函数（在 $\mathrm{T}$ 上），则 $\sum_{j} u\left( \int gh_j d\mu, \int gh_j d\nu \right)$ 不趋于任何

关于 g 的支集的有限开覆盖所成的有向集的极限。

## 解答

---
