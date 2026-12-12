## 题面

采用 §1, No. 6, 命题 6 的记号；对每个 $\alpha \in A$，令 $\mu_{\alpha}$ 为 $G_{\alpha}$ 上的左 Haar 测度，从而 $\mu_{\alpha}$ 的逆极限是左 Haar 测度 $\mu$，定义在 $G$ 上。对每个 $\alpha \in A$，记 $\lambda_{\alpha}$ 为 $K_{\alpha}$ 上的归一化 Haar 测度。

**a)** 设 $p$ 是一个有限数且 $\geqslant 1$，设 $f$ 是 $\mathcal{L}_{\mathrm{F}}^{p}(\mathrm{G},\mu)$ 中的函数（F 为 Banach 空间，或 $\mathrm{F} = \overline{\mathbf{R}}$）。对每个 $\alpha \in \mathbf{A}$，函数

$$
f _ {\alpha} (s) = \int_ {K _ {\alpha}} f (s \xi) d \lambda_ {\alpha} (\xi),
$$

在几乎处处（相对于 $\mu$）定义，属于 $\mathcal{L}_{\mathrm{F}}^{p}(\mathrm{G},\mu)$（练习 9）。证明相对于有向集 A，$f_{\alpha}$ 在 $p$ 阶均值意义下趋于 $f$（使用 §1, No. 6 的引理 2）。

**b)** 假设 A = N 且 p = 1。证明此时 $f_{n}$ 在 G 中几乎处处（相对于 $\mu$）趋于 f（使用类似 Ch. V, §8, Exer. 16 中的方法）。

## 解答

用 $P_\alpha f$ 表示题给平均。商 $G\to G/K_\alpha$ 的推前为 $\mu_\alpha$；另一方面，$\mu_\alpha$ 由归一的 $\lambda_\alpha$ 提升回 $G$ 给出左 Haar 测度，且推前仍为 $\mu_\alpha$，故按 Haar 唯一性等于 $\mu$。于是第 9 题给每个 $P_\alpha$ 是 $L^p(\mu)$ 收缩，且其像在商陪集上恒定。

**(a)** 若 $f\in C_c(G;F)$，由紧支连续函数的左一致连续性，$f(s\xi)-f(s)$ 对 $s$ 一致趋零，当 $\xi$ 趋 $e$。递减紧群 $K_\alpha$ 的交为 $\{e\}$，故最终包含于任意单位邻域。于是在这些群上的平均一致趋向 $f$。取任一足够早的 $\alpha_0$，后续的支集都包含于固定紧集 $\operatorname{supp}f\cdot K_{\alpha_0}$。因此也在 $L^p$ 中趋近。由 $C_c$ 在 $L^p$ 中稠密及收缩估计，结论推广至任意 $f\in L^p$。

**(b)** 记 $P_n=P_{\alpha=n}$。对非负 $g\in L^1$、$t>0$，令
\[
E_n=\{P_ng>t\}\setminus\bigcup_{j<n}\{P_jg>t\}.
\]
可在零测异常陪集上把平均定义为零。因 $K_n$ 递减，$E_n$ 都按 $K_n$ 的陪集饱和，且互不相交。轨道积分公式给 $\int_{E_n}P_n g\,d\mu=\int_{E_n}g\,d\mu$，所以
\[
t\,\mu\!\left(\sup_n P_n g>t\right)\le \sum_n\int_{E_n}g\,d\mu\le\|g\|_1 .
\]
这也适用于非 $\sigma$ 有限的环境，因为相应积分是对可积非负函数及其陪集平均。

对任意 $f\in L_F^1$，取 $h\in C_c(G;F)$。由 (a) 对 $h$ 的逐点收敛和三角不等式，
\[
\limsup_n\|P_nf-f\|\le\sup_n P_n\|f-h\|+\|f-h\|
\]
几乎处处成立。上式的弱型界和 Markov 不等式给左侧超过任意 $t>0$ 的集合的测度至多 $4\|f-h\|_1/t$。让 $h$ 在 $L^1$ 中逼近 $f$，该测度为零。对可数个 $t$ 取并得 $P_n f\to f$ 几乎处处。

---
