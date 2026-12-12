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

a) Frobenius \(X\mapsto X^{q^{e_j}}\) 固定 \(K\) 的系数，故各列同时由同一矩阵 \(g\) 左乘，行列式乘 \(\det(g)\)。特别地，在 \(G_1\) 下不变。

b) \(T\) 是所有非零 \(K\)-线性型按比例等价后，各取首个非零坐标为 \(1\) 的代表的乘积。模去任一这种线性型时，行列式的各行满足其给出的同一个线性关系，因为 Frobenius 固定关系系数。故每种线性型都整除 \(L_{\mathbf e}\)，且诸因子两两不成比例，所以 \(T\) 整除 \(L_{\mathbf e}\)。对 \(\mathbf e_n=(0,1,\ldots,n-1)\)，次数相同，且按 \(X_1>\cdots>X_n\) 的字典序，\(T\) 的首项是 \(X_1^{q^{n-1}}\cdots X_n\)，系数 \(1\)。行列式中该项来自倒序排列，其系数为 \(\epsilon_n=(-1)^{n(n-1)/2}\)。所以按题面给定行列次序，应为 \(L_{\mathbf e_n}=\epsilon_n T\)。例如 \(n=2\) 且特征奇时两者相反。由 a) 知 \(T\) 仍在 \(G_1\) 下不变。

c) 分子和 \(T\) 同时乘 \(\det(g)\)，且商由 b) 是多项式，故 \(Y_i\in R\)。把 \(q^i\) 换为 \(q^n\)，给出次数 \(q^n-q^i\)。

d) 首先 \(X_n\mid T\)。在 \(T/X_n\) 中置 \(X_n=0\)，每个较早 \(Z_j\) 的因子按最后一个系数重复 \(q\) 次，故 \(f(T/X_n)=(T')^q\)。在 \(L_{\mathbf e_i}/X_n\) 中置 \(X_n=0\)，只剩最后一行选择指数 \(0\) 的 Laplace 项，带符号 \((-1)^{n+1}\)。若 \(i\ge2\)，余下指数整体减 \(1\) 后给 \(\mathbf e'_{i-1}\)；若 \(i=1\)，减 \(2\) 后给 \(\mathbf e'_{n-1}\) 的标准序列 \((0,\ldots,n-2)\)。因此在题面原定义下精确式为
\[
f(Y_1)=\epsilon_n(T')^{q(q-1)},\qquad
f(Y_i)=(-1)^{n+1}(Y'_{i-1})^q \quad(i\ge2).
\]
若统一改用 \(\widetilde Y_i=L_{\mathbf e_i}/L_{\mathbf e_n}=\epsilon_nY_i\)，则符号消失，题给的后两式成立。\(f(T)=0\) 在两种规范皆成立。

e) \(n=1\) 时 \(T=X_1\)。若 \(n\ge2\)，一个共同零点由 b) 满足一条非零的 \(K\)-线性关系。可把此关系的系数列为一个行列式 \(1\) 的矩阵的末行（扩成基后缩放另一行），从而用 \(G_1\) 变换使 \(x_n=0\)。所有不变量仍为零，由 d) 得 \(T'\) 及所有 \(Y_i'\) 在剩下坐标上为零。归纳给出剩下坐标全零。

f) 应用习题 5，\(T,Y_1,\ldots,Y_{n-1}\) 代数无关。所需的阶数关系是**次数的乘积**
\[
|G_1|=\frac{\prod_{i=0}^{n-1}(q^n-q^i)}{q-1}
=\deg T\prod_{i=1}^{n-1}\deg Y_i ,
\]
由逐列选基计数及行列式满射得到。故习题 5 b) 给出 \(R_1=K[T,Y_1,\ldots,Y_{n-1}]\)。

g) 商群 \(G/G_1=K^\times\) 在这个多项式环中固定各 \(Y_i\)，并以自然字符缩放 \(T\)。故 \(T\) 的幂次数必须为 \(q-1\) 的倍数，恰得 \(K[T^{q-1},Y_1,\ldots,Y_{n-1}]\)。

---
