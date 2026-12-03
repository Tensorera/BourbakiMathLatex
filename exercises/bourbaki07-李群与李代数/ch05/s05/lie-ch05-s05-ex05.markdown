## 题面

**第 5 题**

\*设 $K$ 是一个域，$S = K[X_1, \ldots, X_n]$ 是 $K$ 上的一个分次多项式代数，由代数无关的齐次元素 $X_i$（次数 $> 0$）生成。

**a)** 设 $Y_{1},\ldots,Y_{n}$ 是 S 中次数 >0 的齐次元素，$R = K[Y_{1},\ldots,Y_{n}]$ 是 S 中由这些元素生成的子代数。证明下列性质等价：

**(i)** $(\mathrm{Y}_1,\dots ,\mathrm{Y}_n)$ 是一个 S-正则序列。

**(ii)** S 在 R 上是整的。

**(iii)** $S$ 中由 $Y_{1},\ldots ,Y_{n}$ 生成的理想在 $S$ 中有有限余维数。

**(iv)** 对任何扩张 $\overline{\mathbf{K}}$（$\mathbf{K}$ 的扩张），方程组 $Y_{i}(x_{1},\ldots ,x_{n}) = 0$（$1\leqslant i\leqslant n$，$x_{i}\in \overline{\mathbf{K}}$）只有平凡解 $(0,\dots ,0)$。

$((\mathrm{i}) \Longleftrightarrow (\mathrm{iii})$ 由 Macaulay 的一个定理得出（Commutative Algebra）；$(\mathrm{iii}) \Longleftrightarrow (\mathrm{iv})$ 由零点定理得出（Commutative Algebra, Chap. V, §3, no. 3, Prop. 2）；(ii) $\Longleftrightarrow (\mathrm{iii})$ 是容易的。）

若这些性质满足，证明诸 $Y_{i}$ 在 K 上代数无关，且 S 是一个自由 R-模，其秩等于

$$
\frac {\prod_ {i} \deg (\mathrm{Y} _ {i})}{\prod_ {i} \deg (\mathrm{X} _ {i})}.
$$

**b)** 设 G 是分次代数 S 的一个有限自同构群，$S^{G}$ 是它的不变元子代数，$Y_{1},\ldots,Y_{n}$ 是 $S^{G}$ 中满足上面条件 (i),…, (iv) 的元素。证明 $S^{G}=K[Y_{1},\ldots,Y_{n}]$ 当且仅当

$$
\operatorname{Card} (\mathrm{G}) = \frac {\prod_ {i} \deg \left(\mathrm{Y} _ {i}\right)}{\prod_ {i} \deg \left(\mathrm{X} _ {i}\right)}. *
$$

## 解答

---
