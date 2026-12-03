## 题面

记号与 exerc. 14 中相同。

**a)** 设 $(x_n')$ 是 $E'$ 中对于拓扑 $\sigma(E', E'')$ 收敛于 0 的一个序列；证明：对每个 $\varepsilon > 0$ ，存在一个有限子集 $H$ （$A$ 的），使得 $\sum_{\alpha \notin H} |x_n'(\alpha)| \leqslant \varepsilon$ 对每个整数 $n$ 都成立。

（用反证法：若该性质不成立，证明此时存在一个数 $\delta > 0$ 、整数的一个递增序列 $(n_k)$ 、A 的有限子集的一个递增序列 $(\mathrm{H}_k)$ ，使得 $\sum_{\alpha \in \mathrm{H}_{k-1}} |x_n'(\alpha)| \leqslant \frac{\delta}{8}$ 对 $n \geqslant n_k$ 成立，$\sum_{\alpha \notin \mathrm{H}_k} |x_n'(\alpha)| \leqslant \frac{\delta}{8}$ 对 $n \leqslant n_k$ 成立，并且

$\sum_{\alpha \in \mathrm{H}_k - \mathrm{H}_{k-1}} |x_n'(\alpha)| \geqslant \frac{\delta}{2}$ ；证明这导致矛盾（“滑动峰”方法）。）

由此推出序列 $(x_{n}^{\prime})$ 对于强拓扑收敛于 0，尽管强拓扑严格细于拓扑 $\sigma (\mathrm{E}',\mathrm{E}'')$ 。

**b)** 证明：若 $(x_{n}^{\prime})$ 是 $E'$ 中对于拓扑 $\sigma(E', E'')$ 的一个 Cauchy 序列，则它对于该拓扑收敛于 $E'$ 中的一点；换言之，$E'$ 对于 $\sigma(E', E'')$ 是半完备的 (III, 第 7 页) 。（证明：对每个 $\varepsilon > 0$ ，存在一个有限子集 $H$ （$A$ 中的），使得对每个整数 n 都有 $\sum_{\alpha \notin H} |x_{n}'(\alpha)| \leqslant \varepsilon$ ；按 a) 的方式用反证法，并利用 a)。）

## 解答

---
