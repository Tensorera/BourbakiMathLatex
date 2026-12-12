## 题面

设 $(T_n)$ 为紧空间的无穷序列，$\mu_n$ 为 $T_n$ 上总质量等于 1 的正测度，$\mu$ 为乘积测度 $\bigotimes_{n=1}^{\infty} \mu_n$（在 $T = \prod_{n=1}^{\infty} T_n$ 上）。

**a)** 设 $f$ 为函数 $\geqslant 0$，$\mu$ -可积（在 $\mathbf{T}$ 上）。设 $(\mathrm{L}_n)$ 为 $\mathbf{N}$ 的子集的递增序列，且令 $\mathrm{M}_n = \mathbf{N} - \mathrm{L}_n$，设 $g = \sup_n f_{\mathrm{L}_n}$，$h = \sup_n f_{\mathrm{M}_n}$（记号见习题 15）。对每个 $\alpha > 0$，设 $\mathrm{A}_{\alpha}$ 为 $t \in \mathbb{T}$ 中使 $g(t) > \alpha$ 的点所成之集，$\mathrm{B}_{\alpha}$ 为 $t \in \mathbb{T}$ 中使 $h(t) > \alpha$ 的点所成之集。证明 $\alpha \cdot \mu(\mathrm{A}_{\alpha}) \leqslant \int f d\mu$ 且 $\alpha \cdot \mu(\mathrm{B}_{\alpha}) \leqslant \int f d\mu$。（指出：$\mathrm{A}_{\alpha}$ 是 $t \in \mathbb{T}$ 中使诸 $f_{\mathrm{L}_n}(t)$ 里至少有一个 $> \alpha$ 的点所成之集，把它表为两两不交的集 $\mathrm{G}_n$ 的可数并，使 $\alpha \cdot \mu(\mathrm{G}_n) \leqslant \int_{\mathrm{G}_n} f d\mu$。）

**b)** 假设 $(\mathrm{L}_n)$ 是 $\mathbf{N}$ 的有限子集的递增序列，其并为 $\mathbf{N}$。证明 $f_{\mathrm{L}_n}$ 几乎处处收敛于 $f$，且 $f_{\mathrm{M}_n}$ 在 $\mathrm{T}$ 中几乎处处收敛于常数 $\int f d\mu$。（对每个 $\varepsilon > 0$，考察一个连续函数 $g$（只依赖有限个变量且满足 $\int |f - g| d\mu \leqslant \varepsilon$），并把 $a$ 应用于函数 $|f - g|$。）

## 解答

**a)** 记 $P_Lf=f_L$。若 $G$ 是（允许局部零修改的）$L$ 坐标可测柱集，则 Fubini 给出 $\int_G P_Lf\,d\mu=\int_G f\,d\mu$。对 $A_\alpha$ 取首次越界的分解
\[
G_j=\{P_{L_j}f>\alpha\}\setminus\bigcup_{i<j}\{P_{L_i}f>\alpha\}.
\]
因 $L_i\subset L_j$，每个 $G_j$ 在 $L_j$ 坐标下可测，故 $\alpha\mu(G_j)\le\int_{G_j}f$，求和即证。对 $B_\alpha$ 先只取 $1,\ldots,N$ 各项，以倒序 $N,\ldots,1$ 作首次越界分解；因 $M_N\subset\cdots\subset M_1$，同一证明适用。最后令 $N\to\infty$。

**b)** 对给定 $\varepsilon>0$，由习题 15 的稠密性取有限坐标连续 $g$，使 $\|f-g\|_1<\varepsilon$。自某个 $n$ 起，$P_{L_n}g=g$ 及 $P_{M_n}g=\int g$，所以
\[
\limsup_n|P_{L_n}f-f|\le \sup_nP_{L_n}|f-g|+|f-g|,\qquad
\limsup_n|P_{M_n}f-\textstyle\int f|\le \sup_nP_{M_n}|f-g|+\varepsilon.
\]
对固定 $\delta>0$ 和 $\varepsilon<\delta/2$，用 **a)** 及 Markov 不等式，左边各超过 $\delta$ 的集合测度至多 $4\varepsilon/\delta$。令 $\varepsilon\to0$，再取 $\delta$ 的可数序列趋零，便得到两项几乎处处收敛。

---
