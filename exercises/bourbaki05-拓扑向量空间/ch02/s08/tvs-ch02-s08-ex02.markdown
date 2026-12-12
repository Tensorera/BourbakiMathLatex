## 题面

证明：当 $z$ 取遍单位圆盘 $|z| \leqslant 1$ （$\mathbf{C}$ 中的单位圆盘）时，由诸点 $(z, z^2, \dots, z^n)$ （空间 $\mathbf{C}^n$ 中的点）生成的凸锥是整个空间 $\mathbf{C}^n$ 。（注意，不可能存在不全为零的复数 $c_k$ ( $1 \leqslant k \leqslant n$ )，使得 $\mathcal{R}\big(\sum_{k=1}^{n} c_k e^{ki\theta}\big) \geqslant 0$ 对 $0 \leqslant \theta \leqslant 2\pi$ 成立；这里利用了这样的事实：$\int_0^{2\pi}e^{ki\theta}d\theta = 0$ 对每个整数 $k\neq 0.$ 成立。）

## 解答

令 $S=\{(z,z^2,\ldots,z^n):|z|=1\}$。它紧，且其凸包 $P$ 在有限维实向量空间 $\mathbf C^n$ 中紧。

$$
\frac1{2\pi}\int_0^{2\pi}(e^{i\theta},e^{2i\theta},\ldots,e^{ni\theta})\,d\theta=0
$$
说明 $0$ 属于 $P$，因为积分是有限凸组合的极限。如果它不是内点，则存在非零实线性型 $\Re(\sum_k c_k z_k)$ 在 $P$ 上非负。它在 $S$ 上的值为连续非负函数，积分零，故恒为零。将该函数乘 $e^{-im\theta}$ 积分，正频率 $m=1,\ldots,n$ 的系数为 $c_m/2$，故全部 $c_m=0$，矛盾。于是 $P$ 含 $0$ 的邻域，其生成锥就是整个 $\mathbf C^n$。只用单位圆已足够，因此题中单位圆盘也给出同一结论。

---
