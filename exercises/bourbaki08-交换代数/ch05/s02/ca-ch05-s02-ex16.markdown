## 题面

**第 16 题**

设 A 是整环，K 是它的分式域，$K'$ 是 K 的次数为 n 的有限扩张，$A'$ 是 $K'$ 中包含 A 的子环，以 $K'$ 为分式域且在 A 上整。设 m 是 A 的一个极大理想，B 是局部环 $A[X]_{mA[X]}$（习题 15）。

**(a)** 子环 $\mathbf{B}' = \mathbf{B}[\mathbf{A}']$ 含于 $\mathbf{K}'(\mathbf{X})$，它在 $\mathbf{B}$ 上整；它的分式域是 $\mathbf{K}'(\mathbf{X})$，且 $[\mathbf{K}'(\mathbf{X}) : \mathbf{K}(\mathbf{X})] = n$。

**(b)** 设 $\mathfrak{m}'$ 是 $\mathbf{A}'$ 的包含 $\mathfrak{m}$ 的任一极大理想，则 $\mathfrak{n}' = \mathfrak{m}'\mathbf{B}'$ 是 $\mathbf{B}'$ 的极大理想；若记 $\mathfrak{n} = \mathfrak{m}\mathbf{B}$，则

$$
[ (\mathbf {A} ^ {\prime} / \mathfrak {m} ^ {\prime}): (\mathbf {A} / \mathfrak {m}) ] = [ (\mathbf {B} ^ {\prime} / \mathfrak {n} ^ {\prime}): (\mathbf {B} / \mathfrak {n}) ]
$$

以及

$$
[ (\mathrm{A} ^ {\prime} / \mathfrak {m} ^ {\prime}): (\mathrm{A} / \mathfrak {m}) ] _ {s} = [ (\mathrm{B} ^ {\prime} / \mathfrak {n} ^ {\prime}): (\mathrm{B} / \mathfrak {n}) ] _ {s}.
$$

（注意 $(\mathbf{A}' / \mathfrak{m}') \otimes_{\mathbf{A}} \mathbf{B}$ 同构于域 $(\mathbf{A}' / \mathfrak{m}')(\mathbf{X})$，由此推出 $\mathbf{B}' / \mathfrak{n}'$ 同构于 $(\mathbf{A}' / \mathfrak{m}')(\mathbf{X}).$）

**(c)** 映射 $m' \mapsto m'B'$ 是从 $A'$ 的包含 m 的极大理想所成之集到 $B'$ 的极大理想所成之集上的双射；逆双射是 $n' \mapsto n' \cap A'$。

## 解答

**(a)** 令 $S=A[X]\setminus\mathfrak mA[X]$，则 $B'=S^{-1}A'[X]$。它由整元生成于 $B$ 上，因而整于 $B$；其分式域显然是 $K'(X)$。$K'/K$ 的一组基在延拓到 $K(X)$ 后仍为基（线性独立由清分母并比较 $X$ 系数得到，而张成的有限维子代数是整环，从而是域），于是扩张次数为 $n$。

**(b)** 令 $k=A/\mathfrak m$、$k'=A'/\mathfrak m'$。有
$$
B'/\mathfrak m'B'=S^{-1}k'[X]=k'(X),
$$
因为 $S$ 在模 $\mathfrak m'$ 后的像恰是 $k[X]\setminus0$，而 $k'/k$ 代数。确实，对任意非零 $g\in k'[X]$ 取包含其系数的有限子扩张 $E/k$，乘以 $g$ 在自由 $k[X]$-模 $E[X]$ 上的非零行列式属于 $k[X]\setminus0$，其伴随矩阵使 $g$ 在该局部化中可逆。因此 $\mathfrak m'B'$ 极大，且 $B/\mathfrak mB=k(X)$。由系数比较，常数域的基在引入有理未定元后仍为基（可逐有限子扩张验证），故总次数保持。可分次数也保持：若 $k'_s$ 为 $k'/k$ 的可分部分，则 $k'_s(X)/k(X)$ 可分，而 $k'(X)/k'_s(X)$ 纯不可分。这个论证也容许剩余域扩张次数无限。

**(c)** $B'$ 整于局部环 $B$，故任意极大理想 $\mathfrak n'$ 在 $B$ 上收缩到 $\mathfrak mB$。它在 $A'$ 上的收缩 $\mathfrak m'$ 是位于 $\mathfrak m$ 上的素理想，故极大。已有 $\mathfrak m'B'\subset\mathfrak n'$，由 (b) 中的极大性只能相等。反过来由 (b) 的剩余域表示，每个 $\mathfrak m'B'$ 在 $A'$ 中的收缩确为 $\mathfrak m'$，所以两个映射互逆。

---
