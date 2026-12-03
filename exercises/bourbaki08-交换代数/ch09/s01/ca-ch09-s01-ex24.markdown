## 题面

**第 24 题**

在习题 1 至 27 中，p 表示一个固定的素数。若 A 是一个环，则维特向量环 W(A) 指的是依附于素数 p 的那个维特向量环。

设 I 是负整数的集合。对每个环 A、A 的每个幂零理想 $\mathfrak{n}$ 以及每个整数 $r \geqslant 0$，令 CW(A, $\mathfrak{n}$, r) 表示 $A^{\mathbf{I}}$ 中由这样的元素 $(a_{i})_{i \in I}$（满足 $a_{-n} \in \mathfrak{n}$，只要 $n \geqslant r$）所组成的子集。换言之，我们有

$$
\mathrm{CW} (\mathrm{A}, \mathfrak {n}, r) = \mathrm{A} ^ {\{0, - 1, \dots , 1 - r \}} \times \mathfrak {n} ^ {\{- r, - r - 1, \dots \}}.
$$

我们给 CW(A, $\mathfrak{n}$, r) 赋以乘积拓扑，其中每个因子 A 或 $\mathfrak{n}$ 都赋以离散拓扑。我们以 CW(A) 表示诸 CW(A, $\mathfrak{n}$, r) 的并，并给 CW(A) 赋以归纳极限拓扑。对这个拓扑而言，CW(A) 是豪斯多夫的，且 CW $^{u}$ (A)（参见习题 23）在 CW(A) 中稠密。CW(A) 的元素称为 A 的维特余向量。

**a)** 设 $t$ 是正整数，$\omega_0, \ldots, \omega_t$ 是满足 $\omega_0$ 非零且 $p^{t+1}$ 整除 $\sum_{i=0}^{t} p^i \omega_i$ 的正整数。则有 $\sum_{i=0}^{t} \omega_i \geqslant t(p-1) + p$。

**b)** 设 $\mathcal{A}$ 是环 $\mathbf{Z}[\mathbf{X},\mathbf{Y}]$，即关于两个未定元族 $\mathbf{X} = (\mathbf{X}_i)_{i\in I}$ 与 $\mathbf{Y} = (\mathbf{Y}_i)_{i\in I}$ 的多项式所成的环。对每个整数 $r\geqslant 0$，令 $\eta_r$ 表示 $\mathcal{A}$ 的由诸 $\mathrm{X}_{-n}$ 与 $\mathrm{Y}_{-n}$（$n\geqslant r$）生成的理想。设 $r$ 与 $s$ 是两个 $\geqslant 1$ 的整数。则有

$$
\mathrm{S} _ {m} \left(\mathrm{X} _ {- m}, \dots , \mathrm{X} _ {0}; \mathrm{Y} _ {- m}, \dots , \mathrm{Y} _ {0}\right) \equiv \mathrm{S} _ {m + 1} \left(\mathrm{X} _ {- m - 1}, \mathrm{X} _ {- m}, \dots , \mathrm{X} _ {0}; \mathrm{Y} _ {- m - 1}, \dots , \mathrm{Y} _ {0}\right)
$$

上式模 $\mathfrak{n}_r^s$ 成立：对每个整数 $m \geqslant r - 1$（若 $s < p$），以及对每个整数 $m \geqslant r - 1 + (s - p) / (p - 1)$（若 $s \geqslant p$）。（用权数的论证证明：两边的差是形如 $\mathbf{X}_{-m-1}^{u_0}\mathbf{Y}_{-m-1}^{v_0}\mathbf{X}_{-m}^{u_1}\mathbf{Y}_{-m}^{v_1}\ldots\mathbf{X}_0^{u_{m+1}}\mathbf{Y}_0^{v_{m+1}}$ 的项以整数为系数的线性组合，其中若令 $\omega_i = u_i + v_i$（对 $0 \leqslant i \leqslant m + 1$），则有 $\omega_0 \neq 0$ 且 $\sum_{i=0} p^i \omega_i = p^{m+1}$。利用

**c)** 设 A 是一个环，n 是 A 的一个幂零理想，r 是正整数，a、b 是 CW(A, n, r) 的两个元素。那么：

**(i)** 对每个整数 $n \geqslant 0$，元素的序列

$$
d _ {m} = \mathrm{S} _ {m} (a _ {- n - m},..., a _ {- n - 1}, a _ {- n}; b _ {- n - m},..., b _ {- n - 1}, b _ {- n})
$$

在 A 中是平稳的。

**(ii)** 对每个整数 $n \geqslant 0$，令 $c_{-n}$ 为前一序列的极限。则元素 $c = (c_i)_{i \in I}$ 属于 CW(A, $\mathfrak{n}$, r)。我们令 $a + b = c$。

**(iii)** 上述加法规则给 CW(A) 赋以一个交换群结构，且与其拓扑相容。对 A 的每个幂零理想 $\mathfrak{n}$ 与每个整数 $r \geqslant 0$，CW(A) 的子集 CW(A, $\mathfrak{n}$, r) 是它的一个拓扑子群。对 CW $^{u}$ (A) 亦然。

**d)** 设 A、B 是两个环，$\varphi$ 是从 A 到 B 的环同态。以 CW( $\varphi$ ) 表示从 CW(A) 到 CW(B) 的、把 $(a_i)_{i\in I}$ 映为 $(\varphi(a_i))_{i\in I}$ 的映射。则 CW( $\varphi$ ) 是群同态且是连续映射。

## 解答

---
