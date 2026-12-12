## 题面

**a)** 设 $(a_{k})_{1\leqslant k\leqslant n}$ 是赋范空间 $E$ 中点的一个有限序列，并设 $(\lambda_k)_{1\leqslant k\leqslant n}$ 是数的一个有限序列，诸数 $>0$ 且满足 $\sum_{k = 1}^{n}\lambda_{k} < 1$ ；令 $\mu_{k} = 1 - \sum_{j = 1}^{k - 1}\lambda_{j}$ （对每个 $k$ ）；那么

$$
\left\| \sum_ {k = 1} ^ {n} \lambda_ {k} a _ {k} \right\| \leqslant \frac {\lambda_ {n}}{\mu_ {n - 1}} \left\| \mu_ {n - 1} a _ {n} + \sum_ {k = 1} ^ {n - 1} \lambda_ {k} a _ {k} \right\| + \frac {\mu_ {n}}{\mu_ {n - 1}} \left\| \sum_ {k = 1} ^ {n - 1} \lambda_ {k} a _ {k} \right\|.
$$

**b)** 设 $(a_{n})$ 是 E 的单位球中点的一个无穷序列，并设 $(\lambda_{n})$ 是数的一个无穷序列，诸数 $>0$ 且满足 $\sum_{n} \lambda_{n} = 1$ 。对每个 $n > 0$ ，令 $\mu_{n} = 1 - \sum_{k=1}^{n-1} \lambda_{k}$ ，并令 $b_{n} = \sum_{k=1}^{n-1} \lambda_{k} a_{k} + \mu_{n} a_{n}$ ；证明：对所有 $n \geqslant 1$ ，我们有

$$
\left\| \sum_ {k = 1} ^ {n} \lambda_ {k} a _ {k} \right\| \leqslant \mu_ {n} \sum_ {k = 1} ^ {n} \frac {\lambda_ {k} \| b _ {k} \|}{\mu_ {k - 1} \mu_ {k}}.
$$

（用归纳法应用 a)。）

**c)** 设 $(\mathrm{C}_n)$ 是 E 中凸集的一个递减序列，包含于单位球中，且满足 $d(0,\mathrm{C}_1)\geqslant \theta >0$ （从而更有 $d(0,\mathrm{C}_n)\geqslant \theta$ 对所有 $n$ ）。设 $(\lambda_{n})$ 是数的一个序列，诸数 $>0$ 且满足 $\sum_{n}\lambda_{n} = 1$ 。证明：存在一个数 $\alpha$ 使得 $\theta \leqslant \alpha \leqslant 1$ ，以及 E 的点的一个序列 $(x_{n})$ ，使得 $x_{n}\in \mathbf{C}_{n}$ 对所有 $n$ ，$\| \sum_{n}\lambda_{n}x_{n}\| = \alpha$ ，且对所有 $n$

$$
\left\| \sum_ {k = 1} ^ {n} \lambda_ {k} x _ {k} \right\| \leqslant \alpha (1 - \theta \sum_ {j = n + 1} ^ {\infty} \lambda_ {j}).
$$

（取 $x_{1}$ 使 $\| x_{1}\|$ 任意接近 $d(0, \mathrm{C}_{1})$ ，然后用归纳法取 $x_{n}$ ，使 $\left\| \sum_{k=1}^{n-1} \lambda_{k} x_{k} + \left(\sum_{j=n}^{\infty} \lambda_{j}\right) x_{n}\right\|$ 任意接近诸数 $\left\| \sum_{k=1}^{n-1} \lambda_{k} x_{k} + \left(\sum_{j=n}^{\infty} \lambda_{j}\right) y\right\|$ 的下确界，其中 $y$ 取遍 $\mathrm{C}_n$ 。然后利用 $b)$ 。）

## 解答

设 $S_n=\sum_{k\le n}\lambda_ka_k$、$S_0=0$，且沿用 $\mu_n=1-\sum_{k<n}\lambda_k$，于是 $\mu_{n+1}=\mu_n-\lambda_n$。

**(a)** 题式的 $\mu_{n-1},\mu_n$ 出现了指标偏移。正确分解是
$$
S_n=\frac{\lambda_n}{\mu_n}(S_{n-1}+\mu_n a_n)+\frac{\mu_{n+1}}{\mu_n}S_{n-1}.
$$
两系数非负，取范数便给相应不等式。按印式取 $n=2,a_2=0,\|a_1\|=1,\lambda_1=0.4,\lambda_2=0.1$，左端 $0.4$、右端 $0.28$，故必须修正。

**(b)** 用上述不等式除以 $\mu_{n+1}$，得
$$
\frac{\|S_n\|}{\mu_{n+1}}\le
\frac{\|S_{n-1}\|}{\mu_n}+\frac{\lambda_n\|b_n\|}{\mu_n\mu_{n+1}}.
$$
从 $S_0=0$ 迭代，得到正确形式 $\|S_n\|\le\mu_{n+1}\sum_{k\le n}\lambda_k\|b_k\|/(\mu_k\mu_{k+1})$。

**(c)** 设各 $C_n$ 非空，并在 $E$ 完备时理解级数的和属于 $E$；一般赋范空间可在完备化中取和。若要求在任意未完备 $E$ 中也有和，结论不成立，例如 $E=c_{00}$ 赋 $\ell^1$ 范数，$C_n=\operatorname{conv}\{e_k:k\ge n\}$，则任取所述 $x_n\in C_n$，所有坐标非负且和必有无限个非零坐标。

先设 $0<\theta<1$，选 $\varepsilon_k>0$ 使 $\sum_k\lambda_k\varepsilon_k/(\mu_k\mu_{k+1})\le\theta(1-\theta)$。归纳取 $x_n\in C_n$，使
$$
d_n:=\inf_{y\in C_n}\|S_{n-1}+\mu_n y\|\le
\|b_n\|\le d_n+\varepsilon_n .
$$
对 $y\in C_{n+1}$，
$S_n+\mu_{n+1}y=S_{n-1}+\mu_n[(\lambda_n/\mu_n)x_n+(\mu_{n+1}/\mu_n)y]$，方括号在 $C_n$。故 $d_{n+1}\ge d_n$。同时 $\|b_n-S_\infty\|\le2\mu_{n+1}\to0$，其中 $S_\infty=\sum_k\lambda_k x_k$，所以 $d_n\uparrow\alpha=\|S_\infty\|$，有 $\theta\le d_1\le\alpha\le1$。由 (b) 的正确公式、$\lambda_k/(\mu_k\mu_{k+1})=1/\mu_{k+1}-1/\mu_k$，
$$
\|S_n\|\le\alpha(1-\mu_{n+1})+\mu_{n+1}\theta(1-\theta)
\le\alpha(1-\theta\mu_{n+1}),
$$
即所求。若 $\theta=1$，所有有限凸组合归一化后在 $C_1$ 内且范数为一，故任取 $x_n$ 即有 $\|S_n\|=1-\mu_{n+1}$、$\alpha=1$。

---
