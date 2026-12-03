## 题面

设 $n$ 为一个整数 $\geqslant 1$，并设 $X_1, \ldots, X_n$ 为不定元。对 $1 \leqslant j \leqslant n$，令 $s_j$ 为次数为 $j$ 的初等对称多项式（关于 $X_i$），且 $u_j = (-1)^{j+1} s_j$ 。令 $S(T) = \prod_{i=1}^{n} (1 - X_i T) = 1 - \sum_{j=1}^{n} u_j T^j$，并对每个 $k \geqslant 1$，设 $p_k = \sum_{i=1}^{n} X_i^k$ ；证明

$$
p _ {k} = \sum a _ {\lambda_ {1} \lambda_ {2} \dots \lambda_ {n}} u _ {1} ^ {\lambda_ {1}} u _ {2} ^ {\lambda_ {2}} \dots u _ {n} ^ {\lambda_ {n}}
$$

求和遍及所有整数组 $(\lambda_{1},\ldots,\lambda_{n})$（诸整数 $\geqslant0$）使得 $\lambda_{1}+2\lambda_{2}+\cdots+n\lambda_{n}=k$，且系数 $a_{\lambda_{1}\lambda_{2}\ldots\lambda_{n}}$ 等于

$$
\frac {k \left(\lambda_ {1} + \lambda_ {2} + \cdots + \lambda_ {n} - 1\right) !}{\lambda_ {1} ! \lambda_ {2} ! \dots \lambda_ {n} !}
$$

（把级数 $S'(T) / S(T)$ 展开为 $T$ 的形式幂级数）。

## 解答

在有理系数的形式幂级数环中，由对数导数有

$$
\sum_{k\ge1}p_kT^k=-T\frac{S'(T)}{S(T)}.
$$

记 $U(T)=\sum_j u_jT^j$，则 $-\log S(T)=\sum_{r\ge1}U(T)^r/r$。对固定的 $(\lambda_j)$，令 $r=\sum_j\lambda_j$。在第 $r$ 项里，$u_1^{\lambda_1}\cdots u_n^{\lambda_n}$ 随 $T^{\sum j\lambda_j}$ 出现，系数为 $r!/(r\prod_j\lambda_j!)$。施加 $T\,d/dT$，在权 $k$ 时再乘 $k$，正得 $k(r-1)!/\prod_j\lambda_j!$。这些系数也是整数，因为 $-TS'/S=TU'(1+U+U^2+\cdots)$ 本来具有整数系数。

---
