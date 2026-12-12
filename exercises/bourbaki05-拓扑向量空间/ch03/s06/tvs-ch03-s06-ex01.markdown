## 题面

Hausdorff 局部凸空间的一个穷竭由一个筛 $C = (C_n, p_n)_{n \geqslant 0}$ （GT, IX, § 6, No. 5, 定义 8）以及对每个 $n \geqslant 0$ 、一个映射 $\rho_n$ （从 $C_n$ 到 E 的所有凸均衡子集所成的集中）给出，它具有下列性质：E1) E 是诸 $\phi_0(c)$ （其中 $c$ 取遍 $C_0$ ）的并；

E2) 对每个 $n$ 及每个 $c \in \mathbf{C}_n$ ，$\phi_n(c)$ 是诸 $\phi_{n+1}(c')$ （其中 $c'$ 取遍 $p_n^{-1}(c)$ ）的并；E3) 对每个序列 $(c_k)_{k \geqslant 0}$ （满足 $c_k \in \mathbf{C}_k$ 且 $c_k = p_k(c_{k+1})$ ，对一切 $k \geqslant 0$ ），存在一个序列 $(\phi_k)$ （由 $>0$ 的数组成），使得对每个序列 $(x_k)$ （E 的点列，满足 $x_k \in \phi_k(c_k)$ ）以及每个序列 $(\lambda_k)$ （实数的，满足 $0 \leqslant \lambda_k \leqslant \rho_k$ ，对一切 $k$ ），级数 $\sum_{k=0}^{\infty} \lambda_k x_k$ 在 E 中收敛。

**a)** 在上述假设下，证明：若此外诸 $\phi_n(c)$ （对 $c \in \mathbf{C}_n$ ）还是闭的，则可以假设诸 $\rho_k$ 已如此选取，使得 $\sum_{k=m}^{\infty} \lambda_k x_k \in \phi_m(c_m)$ （对一切 $m \geqslant 1$）。

（取诸 $\rho_{k}$ 使得 $\sum_{k=0}^{\infty} \rho_{k} \leqslant 1$ ）。

**b)** 假设给定一个筛 C 以及映到 E 的凸均衡子集所成之集中的映射的序列 $(\phi_{n})$ ，满足 E1)、E2) 以及下列条件：E3') 对每个序列 $(c_{k})_{k\geq0}$ （满足 $c_{k}=p_{k}(c_{k+1})$ ，对一切 $k\geq0$ ），存在一个序列 $(\mu_{k})$ （由 >0 的数组成），使得对每个序列 $(x_{k})$ （E 的点列，满足 $x_{k}\in\phi_{k}(c_{k})$ ，对一切 k），点列 $(\mu_{k}x_{k})$ 含于 E 中一个凸的、有界均衡的且半完备的集中。

证明此时条件 E3) 也成立（取 $\rho_{k} = 2^{-k}\mu_{k}$ ）。

称局部凸 Hausdorff 空间为可穷竭的，如果存在 E 的一个穷竭。

## 解答

以下以 $\phi_n$ 表示筛层对应的圆盘，以 $\rho_k$ 表示 E3) 中的正数。

**a)** 沿固定分支，$\phi_{k+1}(c_{k+1})\subset\phi_k(c_k)$，这是 E2) 的直接结果。可把 E3) 给出的每个 $\rho_k$ 同时缩小，令 $\sum_k\rho_k\le1$。对任意 $k\ge m$，$x_k\in\phi_m(c_m)$。由于系数非负且总和不超过 $1$，任一有限尾部部分和 $\sum_{k=m}^N\lambda_kx_k$ 属于凸均衡集 $\phi_m(c_m)$。由 E3) 收敛和该集的闭性，极限也属于其中。其实同样的证明对 $m=0$ 也成立。

**b)** 对固定分支取 E3') 所给的 $\mu_k$，令 $\rho_k=2^{-k}\mu_k$。给定相应 $x_k,\lambda_k$，取一个包含所有 $\mu_kx_k$ 的凸均衡有界半完备集 $D$。把 $\lambda_kx_k$ 写成 $a_k(\mu_kx_k)$，其中 $0\le a_k\le2^{-k}$。所有部分和均落在 $2D$ 中。尾部差落在 $D$ 的一个趋于零的倍数中，故由有界性，部分和是 E 中的 Cauchy 序列。在半完备的 $2D$ 中它收敛，故 E3) 成立。

---
