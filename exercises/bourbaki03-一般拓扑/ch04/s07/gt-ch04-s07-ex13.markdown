## 题面

设 $(u_n)$ 是实数 $\geqslant 0$ 的一个序列，满足 $\lim_{n\to \infty}u_n = 0$ 且 $\sum_{n = 0}^{\infty}u_n = +\infty$ 。设 $(p_n)$ 是数 $>0$ 的一个严格递增序列，满足 $\lim_{n\to \infty}p_n = +\infty$ 。试证：存在一个置换 $\sigma$ （ $\mathbf{N}$ 的），使得对每个 $n\in \mathbf{N}$ ， $\sum_{k = 0}^{n}u_{\sigma (n)}\leqslant p_n$

## 解答

题意是 $\sum_{k=0}^nu_{\sigma(k)}\le p_n$。已选定前 $n$ 项时，记其和为 $S$，并考察尚未用过的最小指标 $j$。若 $S+u_j\le p_n$，取 $\sigma(n)=j$。否则从尚未用过的指标中选足够大的 $k$，使 $u_k<\min(p_n-S,2^{-n})$，取 $\sigma(n)=k$。这个选择可行，因为 $u_k\to0$ 且 $p_n-S>0$，后者来自 $p_n$ 严格递增（第零步用 $S=0$）。

若有指标永未被选取，取最小的一个 $j$。从某一步起它始终是最小未用指标，且此后每步只能选备用项。于是后续所加项总和有限，$S$ 保持有界。但 $p_n\to+\infty$，最终必可选择 $j$，矛盾。故所得单射是排列。

---
