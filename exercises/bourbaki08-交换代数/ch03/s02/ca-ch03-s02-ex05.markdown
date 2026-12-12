## 题面

**第 5 题**

设 A 为带滤过 $(\mathfrak{a}_n)_{n\geqslant 0}$ 的交换滤过环，且 $\mathfrak{a}_0 = \mathbf{A}$。

**(a)** 要使环 gr(A) 由次数有界的一族元素生成，充要条件是存在整数 q，使得对所有 $n$，$\mathfrak{a}_n = \mathfrak{a}_{n+1} + \mathfrak{b}_n$，其中 $\mathfrak{b}_n$ 是理想 $\mathfrak{a}_1^{\alpha_1}\mathfrak{a}_2^{\alpha_2}\ldots\mathfrak{a}_q^{\alpha_q}$ 的各项之和：

$$
\alpha_ {i} \geqslant 0 (1 \leqslant i \leqslant q)
$$

$$
\sum_ {i = 1} ^ {q} i \alpha_ {i} = n.
$$

$$
\mathfrak {a} _ {n} = \mathfrak {a} _ {n + k} + \mathfrak {b} _ {n}
$$

$$
k > 0
$$

**(b)** 要使 $\mathrm{gr}(\mathbf{A})$ 为 Noether 环，充要条件是 $\mathbf{A} / \mathfrak{a}_1$ 为 Noether 环，(a) 的条件成立，并且对 $i \leqslant q$，$\mathfrak{a}_i / \mathfrak{a}_{i+1}$ 是有限生成的 $(\mathbf{A} / \mathfrak{a}_1)$-模（使用第 10 节定理 2 的推论 4）。

**(c)** 设 K 为交换域，A 为二元不定元的多项式环 K[X, Y]。在单项式 $X^{m}Y^{n}$ 的集合上定义全序：规定当 $X^{m}Y^{n} \leqslant X^{p}Y^{q}$，或当 $m + n \leqslant p + q$ 且 $m + n = p + q$ 时，$m \leqslant p$。令 $(\mathbf{M}_{k})$ 为按此升序排列的 X, Y 中单项式序列，并令 $a_{n}$ 为由指标 $M_{k}$ 的 $k \geqslant n$ 生成的 A 的理想。证明 $(a_{n})$ 是与 A 的环结构相容的滤过；关于此滤过，gr(A) 有零因子且不是 Noether 环，尽管 A 是 Noether 整环（使用 (b) 中的判据）；特别地，gr( $a_{1}$ )（在 $a_{1}$ 上取由 A 上滤过诱导的滤过）不是有限生成的 gr(A)-模，尽管 $a_{1}$ 是有限生成的 A-模（参见 § 1, 第 2 节，命题 1 的推论）。~

## 解答

**(a)** 记 $G=\operatorname{gr}A$。要求能用有界次数的一族生成，等价于能用 $G_0,\ldots,G_q$ 的所有齐次元素生成。次数 $n$ 的乘积像恰是 $\mathfrak b_n$ 在 $\mathfrak a_n/\mathfrak a_{n+1}$ 中的像，故充要条件正是 $\mathfrak a_n=\mathfrak a_{n+1}+\mathfrak b_n$。对同一 $q$，$\mathfrak b_{n+1}\subseteq\mathfrak b_n$：每个相应乘积可将一个正次数因子 $\mathfrak a_i$ 改为 $\mathfrak a_{i-1}$（$i=1$ 时相当于去掉这一因子）。迭代即得题面分行排印的 $\mathfrak a_n=\mathfrak a_{n+k}+\mathfrak b_n$ 对所有 $k>0$ 成立，反之取 $k=1$。

**(b)** 若右侧条件成立，则取每个 $G_i$（$1\le i\le q$）的有限组 $G_0$-模生成元，得到有限生成 $G_0$-代数 $G$，由 Hilbert 基定理 Noether。反之，$G_0=G/G_{>0}$ 为 Noether，且理想 $G_{>0}$ 可由有限个齐次元素生成。按次数归纳，这些元素也在 $G_0$ 上生成 $G$ 为代数，故有次数上界 $q$，并且各 $G_i$ 均为有限生成 $G_0$ 模，因为乘积单项式在固定次数只有有限种。

**(c)** 题面的次数比较处应为严格小于，次数相等时再比较 $X$ 指数；否则相同总次数的不同单项式会互相小于等于。把 $1$ 的下标归零，单项式 $M=X^mY^n$ 的下标为
$$
\nu(M)=\binom{m+n+1}{2}+m .
$$
乘以任一单项式不降低下标，故 $\mathfrak a_k$ 就是下标至少为 $k$ 的单项式的 $K$-线性生成。若 $M,N$ 的总次数分别为 $d,e$，计算得 $\nu(MN)=\nu(M)+\nu(N)+de$。这既给出乘法相容性，又说明任意两个正次数分次项的乘积为零。每个 $\mathfrak a_k/\mathfrak a_{k+1}$ 在其次数为一维，故正次数理想是无限维平方零理想，只受 $G_0=K$ 作用，不有限生成。这给出零因子，也证明 $G$ 非 Noether。$\mathfrak a_1=(X,Y)$ 本身有限生成，而其诱导滤过的伴随分次正是上述正次数理想，故不有限生成。

---
