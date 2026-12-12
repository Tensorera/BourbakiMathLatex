## 题面

**a)** 设 $(\mu_n)$ 是一个递减的测度序列 $\geqslant 0$（在局部紧空间 $X$ 上），并设 $\mu$ 是该序列在 $\mathcal{M}_+(X)$ 中的下确界。试证：若 $f$ 是一个函数 $\geqslant 0$，使得从某个指标起 $\mu_n^*(f) < +\infty$，则 $\mu^*(f) = \inf_n \mu_n^*(f)$（当 $g$ 下半连续、为正且满足 $\mu^*(g) < +\infty$ 时，注意存在一个序列 $(h_m)$，它由具有紧支集的连续函数 $\geqslant 0$ 组成，使得 $\sum_{m=1}^{\infty} h_m \leqslant g$ 且 $\mu_n^*(g) = \sum_{m=1}^{\infty} \mu_n^*(h_m)$ 对每个指标 $n$。

**b)** 在离散空间 X = N 上，设 $\mu_{n}$ 是在每个点 $m \geqslant n$ 处放置质量 +1 而定义的测度。试证：递减序列 $(\mu_{n})$ 在 $\mathcal{M}_{+}(X)$ 中的下确界为 0，但对一切 n 有 $\mu_{n}^{*}(X) = +\infty$。

## 解答

**a)** 略去使上积分无穷的有限初段，并记新首项为 $\mu_0$，使 $\mu_0^*(f)<\infty$。取下半连续 $g\ge f$ 且 $\mu_0^*(g)<\infty$。由下半连续上积分定义，选 $\phi_k\in C_c^+(X)$，使 $\phi_k\le g$ 且 $\mu_0(\phi_k)\to\mu_0^*(g)$。令 $E=\bigcup_k\operatorname{supp}\phi_k$。$g-\phi_k$ 是非负下半连续函数，且在 $X\setminus E$ 等于 $g$，所以
\[
\mu_0^*(f\mathbf 1_{X\setminus E})
\le\mu_0^*(g-\phi_k)=\mu_0^*(g)-\mu_0(\phi_k)\longrightarrow0.
\]
因此对每个被 $\mu_0$ 支配的正测度 $\lambda$，用单调性与上积分次可加性知 $\lambda^*(f)=\lambda^*(f\mathbf 1_E)$。

令 $\nu_n=\mu_0-\mu_n$，则它们递增且上确界为 $\nu=\mu_0-\mu$（由上确界、下确界的定义）。对 $f\mathbf 1_E$ 用习题 7 a)，并换回 $f$，得 $\nu_n^*(f)\uparrow\nu^*(f)$。由习题 6 开头证明的正测度可加性，
\[
\mu_n^*(f)=\mu_0^*(f)-\nu_n^*(f)
\longrightarrow\mu_0^*(f)-\nu^*(f)=\mu^*(f).
\]
这里只作有限值的减法，因为都被 $\mu_0^*(f)$ 控制。故所求等式成立。

**b)** 对每个固定点 $m$，相应质量最终为零。故任何被全部 $\mu_n$ 支配的正测度在每个点上均为零，在离散空间即为零测度，所以 $\inf_n\mu_n=0$。但每个 $\mu_n$ 的质量一的点有无穷多个，故 $\mu_n^*(X)=+\infty$。

---
