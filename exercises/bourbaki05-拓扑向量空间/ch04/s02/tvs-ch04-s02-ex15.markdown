## 题面

记号与 exerc. 14 中相同。

**a)** 设 $(x_n')$ 是 $E'$ 中对于拓扑 $\sigma(E', E'')$ 收敛于 0 的一个序列；证明：对每个 $\varepsilon > 0$ ，存在一个有限子集 $H$ （$A$ 的），使得 $\sum_{\alpha \notin H} |x_n'(\alpha)| \leqslant \varepsilon$ 对每个整数 $n$ 都成立。

（用反证法：若该性质不成立，证明此时存在一个数 $\delta > 0$ 、整数的一个递增序列 $(n_k)$ 、A 的有限子集的一个递增序列 $(\mathrm{H}_k)$ ，使得 $\sum_{\alpha \in \mathrm{H}_{k-1}} |x_n'(\alpha)| \leqslant \frac{\delta}{8}$ 对 $n \geqslant n_k$ 成立，$\sum_{\alpha \notin \mathrm{H}_k} |x_n'(\alpha)| \leqslant \frac{\delta}{8}$ 对 $n \leqslant n_k$ 成立，并且

$\sum_{\alpha \in \mathrm{H}_k - \mathrm{H}_{k-1}} |x_n'(\alpha)| \geqslant \frac{\delta}{2}$ ；证明这导致矛盾（“滑动峰”方法）。）

由此推出序列 $(x_{n}^{\prime})$ 对于强拓扑收敛于 0，尽管强拓扑严格细于拓扑 $\sigma (\mathrm{E}',\mathrm{E}'')$ 。

**b)** 证明：若 $(x_{n}^{\prime})$ 是 $E'$ 中对于拓扑 $\sigma(E', E'')$ 的一个 Cauchy 序列，则它对于该拓扑收敛于 $E'$ 中的一点；换言之，$E'$ 对于 $\sigma(E', E'')$ 是半完备的 (III, 第 7 页) 。（证明：对每个 $\varepsilon > 0$ ，存在一个有限子集 $H$ （$A$ 中的），使得对每个整数 n 都有 $\sum_{\alpha \notin H} |x_{n}'(\alpha)| \leqslant \varepsilon$ ；按 a) 的方式用反证法，并利用 a)。）

## 解答

**(a)** 若统一尾估计失败，存在 $\delta>0$ 使任何有限 $H$ 均有某项在 $A\setminus H$ 上的质量大于 $\delta$。取 $H_0=\varnothing$。归纳时，先由逐坐标趋零选 $N>n_{k-1}$，使在 $H_{k-1}$ 上所有 $n\ge N$ 的质量小于 $\delta/8$。再用一个有限集同时控制 $n<N$ 的尾部，使这些尾不超过 $\delta$。由失败假设，对这个集存在 $n_k\ge N$ 尾部仍大于 $\delta$。最后扩展 $H_{k-1}$ 到有限的 $H_k$ 使 $n\le n_k$ 的尾都小于 $\delta/8$。于是 $n_k$ 项在块 $H_k\setminus H_{k-1}$ 上的质量大于 $7\delta/8$。在各个不交块上定义同一个有界标量族 $u$，其值选择为使 $x'_{n_k}(\alpha)u_\alpha=|x'_{n_k}(\alpha)|$ 的相位，块外取零。则
$$
\operatorname{Re}\langle x'_{n_k},u\rangle
>7\delta/8-\delta/8-\delta/8=5\delta/8,
$$
与弱趋零冲突。故尾部一致小，再对相应有限集用逐坐标收敛就得 $\|x'_n\|_1\to0$。弱拓扑仍严格较粗，因为 $\ell^1(A)$ 无限维，任一弱零邻域含非零直线，范数球不含。

**(b)** 若弱 Cauchy 序列不是范数 Cauchy，就有两列指标 $n_k,m_k\to\infty$，使 $\|x'_{n_k}-x'_{m_k}\|_1$ 有正下界。其差序列弱趋零，与 (a) 矛盾。故序列在 Banach 空间 $\ell^1(A)$ 中范数收敛，自然弱收敛；统一尾估计也由范数收敛和控制有限项得到。

---
