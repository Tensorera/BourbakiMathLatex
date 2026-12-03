## 题面

设 $t, n, k$ 为三个 $\geqslant 1$ 的整数，使得 $t \leqslant n$ 且 $n$ 整除 $2^k - 1$ 。设 $S$ 为满足下列条件的最小整数集合：$(1, t) \subset S \subset (1, n)$ ，且条件 $\langle i \in S, 2i \equiv j (\text{mod } n) \text{ 且 } 1 \leqslant j \leqslant n \rangle$ 蕴含 $j \in S$ 。令 $m = \text{Card } S$ 。设 $\xi$ 是一个阶为 $n$ 的元素，含于 $F_2^k$ ，并令 $P(X) = \prod_{j \in S} (X - \xi^j)$ 。

a) 证明 $\mathbf{P}(\mathbf{X})\in \mathbf{F}_2[\mathbf{X}]$ 。

b) 证明：若 $\mathbf{R}(\mathbf{X})\in \mathbf{F}_2[\mathbf{X}]$ 的次数 $< n$ 且是 $\mathrm{P}(\mathbf{X})$ 的非零倍元，则其非零系数严格多于 $t$ 个。

c) 由此构作一个映射 $\varphi: \mathbf{F}_2^n \to \mathbf{F}_2^m$ ，使得当 $u, v \in \mathbf{F}_2^n$ 互异且至多有 $t$ 个不同坐标时，有 $\varphi(u) \equiv \varphi(v)$ 。

d) 当 t = 6、n = 15、k = 4 时，计算 S、m 和 P。

## 解答

**a)** Frobenius 平方在这些根上诱导 $j\mapsto 2j\bmod n$。因 $n$ 为奇数，这是置换，并且稳定 $S$。因此各系数在平方下固定，属于 $\mathbf F_2$。

**b)** 设 $R=\sum_{\ell=1}^s X^{e_\ell}$，其中 $0\le e_1<\cdots<e_s<n$。若 $s\le t$，令 $z_\ell=\xi^{e_\ell}$，由 $R(\xi^j)=0$（$1\le j\le s$）得 $\sum_\ell z_\ell^j=0$。矩阵 $(z_\ell^j)_{1\le j,\ell\le s}$ 是可逆 Vandermonde 矩阵与可逆对角矩阵的乘积，因为 $z_\ell$ 非零且互异。于是全 $1$ 系数向量不可能在核中，矛盾。故 $s>t$。

**c)** 题面的 $\equiv$ 若按等号读，常值映射即已满足。由 b) 得出的结论是 $\varphi(u)\ne\varphi(v)$。把 $u=(u_0,\ldots,u_{n-1})$ 视为 $\sum_i u_iX^i$，令 $\varphi(u)$ 为它除以 $P$ 所得余式的 $m$ 个系数。如果 $u\ne v$ 且相异坐标数至多 $t$，则对应的差多项式非零、次数小于 $n$，且至多有 $t$ 个非零系数。若余式相同，该差被 $P$ 整除，与 b) 矛盾。

**d)** 倍乘 $2$ 的相关轨道为 $\{1,2,4,8\}$、$\{3,6,12,9\}$ 和 $\{5,10\}$。故 $S=\{1,2,3,4,5,6,8,9,10,12\}$，$m=10$。中间一个轨道给出五次分圆多项式，最后一个给出三次分圆多项式，所以
$$
P=(X^2+X+1)(X^4+X^3+X^2+X+1)M_\xi(X).
$$
$M_\xi$ 是 $\xi$ 的极小多项式。两个本原十五次根的 Frobenius 轨道分别给出 $X^4+X+1$、$X^4+X^3+1$，这可由 $\Phi_{15}$ 在 $\mathbf F_2[X]$ 中等于二者之积验证。于是 $P$ 分别为 $X^{10}+X^8+X^5+X^4+X^2+X+1$ 或 $X^{10}+X^9+X^8+X^6+X^5+X^2+1$，依 $\xi$ 所在轨道而定。

---
