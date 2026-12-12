## 题面

¶ 级数 $(u_n)$ 在 $\mathbb{R}$ 中收敛，当且仅当：对每个递增序列 $(p_n)$ （数 $>0$ ，满足 $\lim_{n\to \infty}p_n = +\infty$ ），有 $\lim_{n\to \infty}\left(\left(\sum_{k=0}^{n}p_ku_k\right) / p_n\right) = 0$ （用 § 5 习题 15）。

## 解答

记 $s_n=\sum_{k=0}^nu_k$。分部求和给出
\[
T_n=\frac{\sum_{k=0}^np_ku_k}{p_n}=s_n-\frac1{p_n}\sum_{k=0}^{n-1}(p_{k+1}-p_k)s_k.
\]
若 $s_n\to s$，右边的加权平均趋于 $s$。因为权非负，前任意有限项的总权趋零，且总权 $1-p_0/p_n$ 趋一。因此 $T_n\to0$。

反过来，若 $(s_n)$ 不为 Cauchy 序列，存在 $\varepsilon>0$ 与相继互不相交的有限区间 $[a_j,b_j]$、$a_j\ge1$，使 $\left|\sum_{k=a_j}^{b_j}u_k\right|\ge\varepsilon$。可取不减 $p_n\to+\infty$，令第 $j$ 个区间上 $p_n=j$。于是每段的和等于 $T_{b_j}-(p_{a_j-1}/p_{b_j})T_{a_j-1}$。若 $T_n\to0$，这些段和趋零，矛盾。

若要求 $p_n$ 严格递增，可在第 $j$ 段内取严格递增值于 $[j,j+\eta_j]$，其中 $0<\eta_j<1/2$ 且 $(\eta_j/j)\sum_{k=a_j}^{b_j}|u_k|<\varepsilon/2$，在空隙严格递增地插值。上述差与段和相差不到 $\varepsilon/2$，仍矛盾。

---
