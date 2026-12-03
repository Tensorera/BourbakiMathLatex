## 题面

设G是一个有限群，M是一个 $\mathbf{Z}^{(G)}$ -模。称M是上同调平凡的，如果对G的每个子群H以及每个 $q \in \mathbf{Z}$ ，群 $\hat{\mathrm{H}}^q(\mathrm{H}, \mathrm{M})$ 为零。

a) 证明一个 $\mathbf{Z}^{(G)}$ -模相对于 $\mathbf{Z}$ 是投射的（特别是诱导模，参见练习12）是上同调平凡的。

b) 设n，r，k是三个整数，使得r整除 $(k^{n} - 1)$ ；设G是一个n阶循环群， $\sigma$ 为 G 的一个生成元。将 Z-模 M = Z/rZ 赋予 $\mathbf{Z}^{(G)}$ -模结构，它由 $\sigma m = km$ （对所有 $m \in M$ ）定义。证明：M 相对于 Z 是投射的，当且仅当 n 与 r 互素。

c) 使用 b) 的记号，证明：为了使 $\hat{\mathrm{H}}^{q}(\mathrm{G}, \mathrm{M}) = 0$ 对所有 $q \in \mathbf{Z}$ 成立，其充分必要条件为 $(r, k - 1)(r, 1 + k + \cdots + k^{n-1}) = r$ 。特别地，如果 $r = k^{n} - 1$ ，证明 M 在上同调意义下是平凡的。

d) 由b)和c)，推出一个 $\mathbf{Z}^{(G)}$ -模的例子，它是上同调平凡的，但相对于 $\mathbf{Z}$ 不是投射的，以及一个 $\mathbf{Z}^{(G)}$ -模M的例子，使得 $\hat{\mathrm{H}}^q (\mathrm{G},\mathrm{M}) = 0$ 对所有 $q\in \mathbf{Z}$ 但不是上同调平凡的。

## 解答

**(a)** 诱导模 $\mathbb Z[G]\otimes_{\mathbb Z}U$ 限制到 $H$ 是有限个诱导 $H$-模的直和，按右陪集分解 $\mathbb Z[G]$ 即可看到。相对投射模是诱导模的直因子，故限制后仍相对投射。第 17 题 (b) 给出各 $H$ 的 Tate 群全为零。

**(b)** $\mathbb Z/r\mathbb Z$ 的每个阿贝尔群自同态都是标量乘法，因而与 $G$ 作用交换。第 12 题 (c) 的判据化成 $n\rho=1$。当 $r\ne0$，这等价于 $n$ 在 $\mathbb Z/r\mathbb Z$ 中可逆，即 $(n,r)=1$；若 $r=0$，$\mathbb Z$ 上同样要求 $n=1$。

**(c)** 先按通常模数取 $r>0$，记 $D=k-1$、$S=1+k+\cdots+k^{n-1}$。两者乘积 $DS=k^n-1$ 为 $r$ 的倍数。由周期分解，第 7 题及范数在零次的定义，所有 Tate 群交替为
$$
\ker D/\operatorname{im}S,\qquad \ker S/\operatorname{im}D.
$$
在 $\mathbb Z/r$ 上乘 $a$ 的核阶为 $(r,a)$、像阶为 $r/(r,a)$，因此两个商的阶均为 $(r,D)(r,S)/r$，给出所求等价。若 $r=k^n-1>0$，对子群阶 $s\mid n$ 取生成元 $\sigma^{n/s}$，其 $D'=k^{n/s}-1$、$S'=1+k^{n/s}+\cdots+k^{(s-1)n/s}$ 满足 $D'S'=r$。故两者的绝对值都是 $r$ 的因数，最大公因数的乘积正是 $r$，所以每个子群的 Tate 群都零。

若容许非正 $r$，非零时所有公式用 $|r|$ 代替 $r$。退化的 $r=0$ 时，题列阶数判据不适用，原结论也一般不成立。例如 $k=1,n>1,r=k^n-1=0$ 时 $M=\mathbb Z$ 平凡作用，$\hat H^0(G,M)=\mathbb Z/n$。

**(d)** 对第一例取 $n=2,k=3,r=8$。由 (c) 上同调平凡，但 $(2,8)\ne1$，由 (b) 非相对投射。第二例取 $n=6,k=2,r=3$。在整个群上 $D=1$ 可逆，所有 Tate 群为零；但阶 $3$ 的子群由 $\sigma^2$ 生成，在 $\mathbb Z/3$ 上平凡作用，其范数为零，故零次 Tate 群是 $\mathbb Z/3$。

---
