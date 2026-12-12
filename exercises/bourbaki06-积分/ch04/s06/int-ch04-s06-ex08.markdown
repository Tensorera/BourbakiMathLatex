## 题面

设 $\mu$ 是区间 $X = [0, +\infty[$ 上的 Lebesgue 测度。

**a)** 设 $k > 1$、$h < k$ 是两个实数。证明对每个 $n \geqslant 1$ 以及每个数 $p$（满足 $1 \leqslant p \leqslant +\infty$），函数 $f_n(x) = n^h / (x + n)^k$ 属于 $\mathcal{L}^p$；证明 $\mathrm{N}_p(f_n)$ 随 $1/n$ 趋于 0（对 $p > 1 / (k - h)$），但诸 $\mathrm{N}_p(f_n)$ 的序列不有界（对 $p < 1 / (k - h)$）。

**b)** 设 $k$ 是 $< 1$ 的数；证明对每个 $n > 1$ 以及每个数 $p$（满足 $1 \leqslant p \leqslant +\infty$），函数 $g_n(x) = n^k e^{-nx}$ 属于 $\mathcal{L}^p$；证明 $\mathrm{N}_p(g_n)$ 随 $1/n$ 趋于 0（对 $p < 1/k$），但诸 $\mathrm{N}_p(g_n)$ 的序列不有界（对 $p > 1/k$）。

由 $a)$ 与 $b)$ 推出：若 $1 \leqslant p < q \leqslant +\infty$，则 $\mathcal{L}^p \cap \mathcal{L}^q$ 上由 $\mathcal{L}^p$ 的拓扑与 $\mathcal{L}^q$ 的拓扑诱导出的两个拓扑不可比较。

**c)** 若 $\mu$ 是区间 $[0,1]$ 上的 Lebesgue 测度，类似地证明：若 $p < q$，则 $q$ 阶平均收敛拓扑严格细于 $p$ 阶平均收敛拓扑（在 $\mathcal{L}^q$ 上）。

## 解答

**a)** 对有限 $p$，直接积分得
$$
N_p(f_n)=(kp-1)^{-1/p}n^{h-k+1/p},\qquad N_\infty(f_n)=n^{h-k}.
$$
各范数都有限，且幂指数在 $p>1/(k-h)$ 时为负，在 $p<1/(k-h)$ 时为正，等于临界值时范数为正的常数。

**b)** 直接积分同样给出
$$
N_p(g_n)=p^{-1/p}n^{k-1/p}\quad(p<\infty),\qquad N_\infty(g_n)=n^k.
$$
所述以 $1/k$ 划分的结论要求 $0<k<1$。例如 $k=-1$ 时字面条件 $p>1/k$ 对所有 $p$ 成立，但范数均趋于零。上面的公式覆盖任意 $k<1$，包括 $k=0$。

现取 $1/q<c<1/p$，约定 $1/\infty=0$。在 a) 取 $k-h=c$，则 $f_n$ 在 $q$ 阶趋于零而在 $p$ 阶不趋于零。在 b) 取 $k=c$ 则反之，故两种拓扑不可比较。

**c)** 在概率测度上，Hölder 给出 $N_p\le N_q$，亦含 $q=\infty$。取 $h_n=n^{1/q}\mathbf1_{[0,1/n]}$，在 $q=\infty$ 时取系数 $1$，则 $N_q(h_n)=1$ 而 $N_p(h_n)\to0$，所以加细是严格的。

---
