## 题面

设 E 是一致凸 Banach 空间（V, p. 67, 习题 31）。则存在一个数 θ，使得 $\frac{3}{4} \leqslant \theta < 1$，且使得 E 中的关系 $\|x - y\| \geqslant \frac{1}{2} \sup (\|x\|, \|y\|)$ 蕴含 $\left\|\frac{1}{2}(x + y)\right\| \leqslant \theta \sup (\|x\|, \|y\|)$。

**a)** 设 $(x_{n})$ 是 E 中点的序列，满足 $\| x_{n}\| \leqslant \mathbf{M}$，且该序列对 $\sigma (\mathrm{E},\mathrm{E}^{\prime})$ 收敛于 0。证明：若对一个指标 $p$ 有 $\| x_p\| \geqslant \frac{1}{2}\mathbf{M}$，则存在 $q > p$ 使得 $\| x_p - x_q\| >\frac{1}{2}\mathbf{M}$，从而 $\left\| \frac{1}{2} (x_p + x_q)\right\| \leqslant \theta \mathbf{M}$（用反证法论证，注意对所有 $x^{\prime}\in \mathrm{E}^{\prime}$（满足 $\| x^{\prime}\| = 1$），我们有 $\langle x_p,x'\rangle = \lim_{n\to \infty}\langle x_p - x_n,x'\rangle$）。

由此推出：存在一个严格递增映射 $\ell$（从 $\mathbf{N}$ 到其自身），使得 $\left\| \frac{1}{2} (x_{\ell(2n)} + x_{\ell(2n+1)})\right\| \leqslant \mathrm{M}\theta$，且使得若 $x_{n}^{(1)} = \frac{1}{2} (x_{\ell(2n)} + x_{\ell(2n+1)})$，则序列 $(x_{n}^{(1)})$ 对 $\sigma(\mathrm{E},\mathrm{E}')$ 收敛于 0，并且 $\| x_n^{(1)}\| \leqslant \mathrm{M}\theta$（对所有 $n$）。
**b)** 证明：存在一个序列 $(x_{n_k})$（从 $(x_{n})$ 中抽取），使得若置 $y(k) = x_{n_k}$，我们有下列性质：对每个整数 $p > 1$、每个整数 $q < p$ 与每个整数 $i$（满足 $1 \leqslant i \leqslant 2^{p - q}$），

$$
\left\| y ((i - 1) 2 ^ {q} + 1) + y ((i - 1) 2 ^ {q} + 2) + \dots + y (i 2 ^ {q}) \right\| \leqslant \mathrm{M} \theta^ {q}.
$$

（迭代 $a$ ) 的步骤，构造一个序列 $(x_{n}^{(k + 1)})$（从序列 $(x_{n}^{(k)})$ 出发），其方式与 $(x_{n}^{(1)})$ 由 $(x_{n})$ 构造的方式相同；然后使用一个适当的「对角线方法」。）$c)$ 设 $r$ 与 $q$ 是两个整数 $>1$。由 $b$ ) 推出：若 $r2^{q}\leqslant k\leqslant (r + 1)2^{q}$，则

$$
\left\| x _ {n _ {1}} + x _ {n _ {2}} + \dots + x _ {n _ {k}} \right\| \leqslant (2 ^ {q} - 1) \mathrm{M} + 2 ^ {q} \mathrm{M} + (r - 1) 2 ^ {q} \mathrm{M} \theta^ {q}
$$

（把左端的和分解成若干个子集，方法是让 h 从 1 变到 $2^{q}$，然后从 $(j - 1)$ $2^{q} + 1$ 变到 $j2^{q}$（对 $2 \leqslant j \leqslant r$），然后从 $r2^{q} + 1$ 变到 k）。

**d)** 证明：对 E 中每个有界序列 $(x_{n})$，存在一个抽取的序列 $(x_{n_{k}})$，使得平均值的序列 $(x_{n_{1}} + \cdots + x_{n_{k}})/k$ 对 E 的初始拓扑收敛（Banach-Saks-Kakutani 定理）。（利用 E 是自反的这一事实，化归为序列 $(x_{n})$ 对 $\sigma(\mathrm{E}, \mathrm{E}')$ 收敛于 0 的情形，并对足够大的 q 与 r 利用 c)。）

## 解答

---
