## 题面

**第 6 题** ¶

\*设 n 是一个整数 ≥ 1，q 是一个素数的幂，K = F\_q，V = K\^{}n，G = GL(n, K)，G\_1 = SL(n, K)。把 G 与群 GL(V) 等同。此外，用 S 表示代数 S(V) = K[X\_1, …, X\_n]，用 R（相应地，R\_1）表示 S 中由在 G（相应地，G\_1）下不变的元素组成的子代数。

**a)** 设 $\mathbf{e} = (e_1, \ldots, e_n)$ 是一个整数序列 $\geqslant 0$。置

$$
\mathrm{L} _ {\mathbf {e}} = \det (\mathrm{X} _ {i} ^ {q ^ {e _ {j}}}).
$$

这是 $S$ 的一个元素。

证明

$$
g. \mathrm{L} _ {\mathbf {e}} = \det (g) \mathrm{L} _ {\mathbf {e}} \text {for all} g \in \mathrm{G}.
$$

（注意，若 $g.X_i = \sum_j a_{ij} X_j$，则 $g.X_i^{q^e} = \sum_j a_{ij} X_j^{q^e}$。）特别地，$L_e$ 属于 $R_1$。

**b)** 设 $j \in [1, n]$。置

$$
Z _ {j} = \prod_ {(a _ {i j})} (X _ {j} + \sum_ {i > j} a _ {i j} X _ {i}),
$$

其中乘积取遍 K 的元素的所有族 $(a_{ij})_{j < i\leqslant n}$。设

$$
\mathrm{T} = \prod_ {j = 1} ^ {n} Z _ {j}.
$$

证明 T 整除所有 $L_{e}$。由此推出 $T = L_{e_{n}}$，其中 $e_{n} = (0, 1, \ldots, n - 1)$，且 T 在 $G_{1}$ 下不变。

**c)** 用 $\mathbf{e}_i$（$1 \leqslant i \leqslant n - 1$）表示序列 $(0, 1, \ldots, i - 1, i + 1, \ldots, n)$，并置 $\mathrm{Y}_i = \mathrm{L}_{\mathbf{e}_i} / \mathrm{T}$，cf.~b)。证明诸 $\mathrm{Y}_i$ 属于 R 且 $\deg(\mathrm{Y}_i) = q^n - q^i$。

$d)$ 设 $S' = K[X_1, \ldots, X_{n-1}]$，并设 $T', Y_1', \ldots, Y_{n-2}'$ 是 $S'$ 中以与 $T, Y_1, \ldots, Y_{n-1}$ 同样的方式（但把 $n$ 换成 $n-1$）定义的元素。设 $f: S \to S'$ 是由

$$
f \left(\mathrm{X} _ {i}\right) = \mathrm{X} _ {i} (1 \leqslant i \leqslant n - 1), f \left(\mathrm{X} _ {n}\right) = 0.
$$

定义的同态。证明

$$
f (\mathrm{T}) = 0, \quad f (\mathrm{Y} _ {1}) = \mathrm{T} ^ {\prime q (q - 1)}, \quad f (\mathrm{Y} _ {i}) = \mathrm{Y} _ {i - 1} ^ {\prime q} \quad \text{对} \quad 2 \leqslant i \leqslant n - 1.
$$

**e)** 证明族 $(T, Y_{1}, \ldots, Y_{n-1})$ 满足 Exerc. 5 的条件 (iv)。（设 $x = (x_{1}, \ldots, x_{n})$ 是方程组 $(T, Y_{1}, \ldots, Y_{n-1})$ 在 K 的一个扩张 $\overline{K}$ 中的一个零点。由于 x 是 T 的零点，诸 $x_{i}$ 满足至少一个系数在 K 中的非平凡线性关系。必要时用 $G_{1}$ 的一个元素变换 x，可以假设 $x_{n} = 0$。应用 d) 并对 n 用归纳法完成证明。）

$f)$ 证明 $\mathbf{R}_1 = \mathbf{K}[\mathbf{T},\mathbf{Y}_1,\dots ,\mathbf{Y}_{n - 1}]$，且 $\mathrm{T},\mathrm{Y}_1,\dots ,\mathrm{Y}_{n - 1}$ 代数无关（“Dickson 定理”——应用 e) 与 Exerc. 5，并注意 $\mathbf{G}_1$ 的阶等于 $\deg (\mathrm{T}) = \sum_{i}\deg (\mathrm{Y}_i)$）。

**g)** 证明 $R = K[T^{q-1}, Y_{1}, \ldots, Y_{n-1}]$。

## 解答

---
