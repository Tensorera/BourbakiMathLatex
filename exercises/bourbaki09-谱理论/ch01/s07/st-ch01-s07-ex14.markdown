## 题面

在下面的习题中，所有 Banach 空间都取在 C 上。

给出一个复 Hilbert 空间及 $u \in \mathcal{L}(\mathrm{E})$ 的例子，使 $\iota(u)$ 不是闭的。

## 解答

在 $E=\ell^2(\mathbb N)$ 取单边后移 $u(a_0,a_1,\ldots)=(a_1,a_2,\ldots)$。对每个 $|\lambda|<1$，向量 $(1,\lambda,\lambda^2,\ldots)$ 是本征向量，故 $\lambda$ 属于数值域。反之，若单位向量 $x$ 满足 $|\langle x,ux\rangle|=1$，因 $\|u\|=1$，Cauchy–Schwarz 等号迫使 $ux=\lambda x$ 且 $|\lambda|=1$。该本征方程给 $x_n=\lambda^n x_0$，在 $\ell^2$ 中只有零解，矛盾。故数值域恰为开单位盘，因而不闭。

---
