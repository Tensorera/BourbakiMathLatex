## 题面

**第 2 题**

令 G 为由实数序列 $(\lambda_{1}, \lambda_{2}, \ldots)$ 组成的 Hilbert 空间, 满足 $\sum_{i} \lambda_{i}^{2} < +\infty$. 将 G 视为实李群. 令 $G_{n}$ 为由 $(\lambda_{1}, \lambda_{2}, \ldots) \in G$ 组成的集合, 其中对  有 $\lambda_{m} \in \frac{1}{m} Z$. 各 $1 \leqslant m \leqslant n$$G_{n}$ 是 G 的闭李子群, 因而 $H = \bigcap_{n} G_{n}$ 是 G 的闭子群. 但此群全不连通且非离散, 因而不是 G 的李子群.

## 解答

对每个有限 $n$，
$$
G_n=\left(\prod_{m=1}^n \tfrac1m\mathbb Z\right)\times \ell^2(\{n+1,n+2,\ldots\}).
$$
在希尔伯特空间的正交坐标分解下，前一个有限乘积为闭离散子流形，所以 $G_n$ 是闭李子群。交 $H$ 为闭子群。每个坐标的连续投影在 $H$ 上取值于离散集，故连通子集的每个坐标均恒定，只能为单点。另一方面，$m^{-1}e_m\in H\setminus\{0\}$ 且范数趋零，所以 $H$ 不离散。如果它是实李子群，其单位附近就与实 Banach 空间的开集同胚；这类开集局部连通，且全不连通只可能零维而离散。矛盾。

---
