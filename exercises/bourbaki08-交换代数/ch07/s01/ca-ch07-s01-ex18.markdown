## 题面

**第 18 题** ¶

设 $A = \bigoplus_{n \in \mathbf{Z}} A_n$ 为具有正次数的分次 Krull 整环，且 $A_0$ 是域；令 $m = \bigoplus_{n \geqslant 1} A_n$ ，它是 $A$ 的极大理想。令 $S$ 为齐次元 $\neq 0$ 的 $A$ 所成的乘性集，从而环 $S^{-1}A$ 是主理想整环（习题 16 (b)）。

**(a)** 设 p 是 A 的一个高度为 1 且与 A --- m 相交的素理想；则 p 不是分次的（否则 p = A），并且 S $^{-1}$ p 是 S $^{-1}$ A 的主理想，由形如 x = 1 + x $_{1}$ + · · · + x $_{n}$ 的元素生成，其中 x $_{j}$ ∈ (S $^{-1}$ A) $_{j}$。将 p 中形如 1 + a $_{1}$ + · · · + a $_{q}$ 的元素（a $_{i}$ ∈ A $_{i}$）在 S $^{-1}$ A 中写成 x 的倍数，并使用第五章，§ 1，第 3 节，命题 11，证明 x ∈ p；最后将 p 的每个元素在 S $^{-1}$ A 中写成 x 的倍数，证明 p = Ax。

**(b)** 由 (a) 推出 C(A) 与 C(A $_{m}$ ) 典范同构（使用第 10 节命题 17）。

## 解答

**(a)** 任何真分次理想的零次部分都为零，因为 $A_0$ 是域，故它包含于 $\mathfrak m$。因此所给 $\mathfrak p$ 非分次；结合习题 16 (a)，$\mathfrak p$ 不与 $S$ 相交。它在 $R=S^{-1}A$ 中扩张为非零主素理想。若分次平凡，则这样的 $\mathfrak p$ 本不存在；否则 $R$ 为 Laurent 多项式环，选择生成元 $x$，将最低非零齐次分量通过乘一个齐次单位归一化为次数零及值 $1$，便得 $x=1+x_1+\cdots+x_n$。

由 $\mathfrak p$ 遇到 $A\setminus\mathfrak m$，取 $f=1+\sum_{i\ge1}a_i\in\mathfrak p$。在 $R$ 中写 $f=xy$。最低次数在乘积中相加，故 $y$ 的最低次数也为零，常数分量为 $1$。引入外部标记 $U$，把各齐次分量乘 $U$ 的相应幂，得到
$$
1+\sum_i a_iU^i=\Bigl(1+\sum_i x_iU^i\Bigr)\Bigl(1+\sum_i y_iU^i\Bigr)
$$
在 $\operatorname{Frac}(A)[U]$ 中的恒等式。对每项多项式作反序（用其次数乘相应的 $U$ 幂，并以 $U^{-1}$ 代入），得到 $A[U]$ 中首一多项式的两个首一分式域因子。因 $A$ 整闭，其因子系数均属于 $A$（由根的整性及基本对称函数），故 $x_i,y_i\in A$，特别是 $x\in\mathfrak p R\cap A=\mathfrak p$。

任取 $0\ne g\in\mathfrak p$，写 $g=xz$ 于 $R$。由最低次数相加，$z$ 不含负次数。逐次比较齐次分量，$z_j=g_j-\sum_{i\ge1}x_i z_{j-i}$，于是由归纳各 $z_j\in A$，即 $z\in A$。故 $\mathfrak p=Ax$。

**(b)** 类群局部化同态 $C(A)\to C(A_{\mathfrak m})$ 满射，核由与 $A\setminus\mathfrak m$ 相交的高度一素理想的类生成。由 (a) 全为主类，故核为零。

---
