## 题面

**第 10 题** ¶

设 A 为交换环。对有限生成自由 A-模 $L = A^n$ 的每个子模 R，用 $c_1(R)$ 表示由诸 $\langle x, x^* \rangle$ 生成的理想，其中 $x$ 取遍 R，$x^*$ 取遍对偶 $L^*$；记 $c_k(R) = c_1\left(\operatorname{Im}\left(\bigwedge^k R\right)\right)$，其中 $\operatorname{Im}\left(\bigwedge^k R\right)$ 是 R 的 $k$ 次外幂在 $\bigwedge^k L$ 中的典范像。若 $R_1 \subset R_2$ 是 L 的两个子模，则 $c_k(R_1) \subset c_k(R_2)$ 对所有 $k$ 成立。

**(a)** 设 M 为有限生成 A-模；M 同构于一个商模 L/R，其中对某个适当的 n 有 $L = A^{n}$。证明：理想序列 $(\mathfrak{a}_{k})_{k \geqslant 0}$（满足 $\mathfrak{a}_{k} = \mathfrak{c}_{n-k}(R)$，这里 $k \leqslant n$；$\mathfrak{a}_{k} = A$，这里 k > n）与 M 表成 L/R 的方式无关。（先考虑 L/R 与 L/R' 同构的情形；然后注意，$A^{n}/R$ 同构于 $A^{n+h}/(R \times A^{h})$，对所有 h > 0。）我们记 $\mathfrak{d}_{k}(M) = \mathfrak{a}_{k}$（对所有 $k \geqslant 0$），并称它们为与 M 相伴的行列式理想。于是 $\mathfrak{d}_{k}(M) \subset \mathfrak{d}_{k+1}(M)$ 对 $k \geqslant 0$ 成立。

**(b)** 若 $\mathbf{A}$ 是主理想整环且 $\mathbf{M} = \mathbf{L} / \mathbf{R}$，其中 $\mathbf{L}$ 是自由且有限生成的，证明理想 $\mathfrak{c}_{k + 1}(\mathbb{R})(\mathfrak{c}_k(\mathbb{R}))^{-1}$ 是 $\mathbf{R}$ 在 $\mathbf{L}$ 中的不变因子。

**(c)** 设 $r = \gamma(\mathbf{M})$ 为 $\mathbf{M}$ 的生成系的最小基数，$r_0$ 为最小整数 $h$，使 $\mathfrak{d}_h(\mathbf{M}) = \mathbf{A}$。证明 $r_0 \leqslant r$，并给出一个使 $r_0 < r$ 的例子（取 $\mathbf{A}$ 为 Dedekind 整环）。

**(d)** 若 $a$ 是 $\mathbf{M}$ 的零化子，证明 $\mathfrak{d}_0(\mathbf{M}) \subset \mathfrak{a}$，且 $\mathfrak{a}^{r - k} \subset \mathfrak{d}_k(\mathbf{M})$ 对 $k \leqslant r = \gamma (\mathbf{M})$ 成立。

**(e)** 设 $\mathbf{M}$ 是子模 $\mathbf{M}_i$（$1 \leqslant i \leqslant h$）的直和。证明

$$
\mathfrak {d} _ {k} (\mathbf {M}) = \sum \mathfrak {d} _ {k _ {1}} (\mathbf {M} _ {1}) \dots \mathfrak {d} _ {k _ {n}} (\mathbf {M} _ {n})
$$

其中和式取遍有限序列 $(k_{i})_{1\leqslant i\leqslant h}$（满足 $\sum_{i = 1}^{h}k_{i} = k.$）

**(f)** 若 N 是 M 的有限生成子模，则 $\mathfrak{d}_{k}(\mathbf{M}/\mathbf{N}) \subset \mathfrak{d}_{k}(\mathbf{M})$ 对所有 $k \geqslant 0$ 成立。证明：

$$
\sum_ {j = 0} ^ {k} \mathfrak {d} _ {j} (\mathrm{N}) \mathfrak {d} _ {k - j} (\mathrm{M} / \mathrm{N}) \subset \mathfrak {d} _ {k} (\mathrm{M}).
$$

**(g)** 设 K 为域，A 为多项式环 K[X, Y, Z]，m 为极大理想 AX + AY + AZ，q 为由 X、Y²、YZ 与 Z² 生成的理想。考虑 A-模 M = A/q 及其子模 N = m/q。证明 $\mathfrak{d}_{0}(M) = \mathfrak{q}, \mathfrak{d}_{1}(M) = A, \mathfrak{d}_{0}(N) = m^{2}$ 且 $\mathfrak{d}_{1}(N) = m$。

## 解答

---
