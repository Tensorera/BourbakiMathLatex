## 题面

**第 6 题**

置 $b_{i}(\mathrm{G}) = \dim_{\mathbf{R}} \mathrm{H}^{i}(\mathrm{G})$（对 $i \geq 0$），且若 $\mathrm{X}$ 表示一个不定元，置 $\mathrm{P}_{\mathrm{G}}(\mathrm{X}) = \sum_{i \geq 0} b_{i}(\mathrm{G}) \mathrm{X}^{i}$。

**a)** 证明 $b_{i}(\mathrm{G}) = \int_{\mathrm{G}} \mathrm{Tr} \wedge^{i} (\mathrm{Ad} g) dg$ 与 $\mathrm{P}_{\mathrm{G}}(\mathrm{X}) = \int_{\mathrm{G}} \det(1 + \mathrm{X}. \mathrm{Ad} g) dg$（参见~附录 II，引理 1）。

**b)** 推出等式 $\sum_{i} b_{i}(\mathrm{G}) = 2^{r}$，以及 $\sum_{i} (-1)^{i} b_{i}(\mathrm{G}) = 0$（当 $\dim \mathrm{G} > 0$ 时）（利用 H. Weyl 公式，或 §2 的习题 8）。

**c)** 取 $\mathrm{G} = \mathbf{U}(n, \mathbf{C})$。证明 $\mathrm{P}_{\mathrm{G}}(\mathrm{X})$ 是 $(\mathrm{X}_1 \ldots \mathrm{X}_n)^{2n-2}$ 在多项式 $\frac{1}{n!}(1 + \mathrm{X})^n \prod_{\substack{1 \leq i, j \leq n \\ i \neq j}} (\mathrm{XX}_i + \mathrm{X}_j)(\mathrm{X}_i - \mathrm{X}_j)$（系数在 $\mathbf{Z}[\mathrm{X}]$ 中）中的系数。

## 解答

**a)** 在 $\Lambda^i\mathfrak g^*$ 上，Haar 平均是到不变向量的投影。因此其迹由习题 4 e) 等于 $b_i(G)$。对偶表示的迹可代入 $g^{-1}$ 后写成 $\operatorname{Tr}(\Lambda^i\operatorname{Ad}g)$，而 Haar 测度在反演下不变。最后用 $\det(1+XA)=\sum_i X^i\operatorname{Tr}(\Lambda^i A)$ 得后一公式。

**b)** 在 $T$ 上，伴随特征值为 $r$ 个 $1$ 和每对 $\alpha(t),\alpha(t)^{-1}$。故令 $X=1$ 后，Weyl 积分的分母平方因子与行列式相乘得到
$$
2^r\prod_{\alpha>0}(1-\alpha(t)^2)(1-\alpha(t)^{-2}).
$$
平方映射保持环面的概率 Haar 测度，所以对此积分再除以 $w(G)$，按常值函数 $1$ 的 Weyl 积分式恰得 $2^r$。若 $\dim G>0$，则 $r\ge1$，每个元素的伴随作用都有不动向量；因此 $X=-1$ 时行列式为零，给出交错和。

**c)** 写 $t=\operatorname{diag}(X_1,\ldots,X_n)$，伴随根值为 $X_i/X_j$（$i\ne j$）。用 Weyl 积分，在概率 Haar 测度下取 Laurent 多项式的常数项，得到
$$
P_G(X)=\operatorname{CT}\left[
\frac{(1+X)^n}{n!}
\prod_{i\ne j}(1+XX_i/X_j)(1-X_i/X_j)
\right].
$$
乘通分母得到 $(X_1\cdots X_n)^{2n-2}$；分子每对的差可由 $X_j-X_i$ 同时改写成 $X_i-X_j$，因为总符号为 $(-1)^{n(n-1)}=1$。故常数项就是题列的指定系数。该指定系数确在 $\mathbb Z[X]$；除以 $n!$ 后整个多项式的其他系数一般在 $\mathbb Q[X]$，例如 $n=2,X=0$ 时 $X_1^3X_2$ 的系数为 $-1/2$。

---
