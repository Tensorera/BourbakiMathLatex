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

---
