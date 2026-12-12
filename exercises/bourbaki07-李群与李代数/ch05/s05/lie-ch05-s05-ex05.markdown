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

a) 多项式环是 Cohen–Macaulay 环，因而 \(n\) 个齐次正次数元为正则序列，当且仅当它们是齐次参数系，即商有限维，这给 (i)\(\Leftrightarrow\)(iii)。在代数闭包上，有限维的齐次商恰当零点集只有原点：此时由零点定理，各 \(X_i\) 的某个幂在理想中；反之若商有限维，高次齐次分量为零，同样各 \(X_i\) 幂为零。向域扩张保持维数有限性，给 (iii)\(\Leftrightarrow\)(iv)。

若 \(S\) 在 \(R\) 上整，则由有限生成得 \(S\) 是有限 \(R\)-模，模去所有 \(Y_i\) 后得到有限维 \(K\)-空间。反过来，从有限维商取齐次基的代表，在 \(S\) 内按次数归纳：扣去同次数代表的 \(K\)-线性组合后，元素属于 \((Y_1,\ldots,Y_n)\)，其各系数次数更低，故代表生成 \(S\) 为有限 \(R\)-模，得到整性。这证明余下等价。整性还使两分式域超越次数相同，由 \(S\) 的超越次数 \(n\) 得 \(Y_i\) 代数无关。

令 \(d_i=\deg Y_i,\ e_i=\deg X_i\)。正则序列的逐项乘法正合列给商 \(S/(Y)\) 的 Hilbert 级数 \(\prod(1-t^{d_i})/\prod(1-t^{e_i})\)。用上面选的齐次代表构成自由分次 \(R\)-模满射到 \(S\)。源的 Hilbert 级数为该商级数再乘 \(\prod(1-t^{d_i})^{-1}\)，恰等于 \(S\) 的，故满射在每次分量上同构。秩是商的维数，令 \(t\to1\) 即得 \(\prod d_i/\prod e_i\)。

b) \(\operatorname{Frac}(S^G)=\operatorname{Frac}(S)^G\)：不变分式可乘分母的群范数使分子分母都不变。由有限群的域不动点定理，\([\operatorname{Frac}S:\operatorname{Frac}(S^G)]=|G|\)。a) 则给 \([\operatorname{Frac}S:\operatorname{Frac}R]=\prod d_i/\prod e_i\)。若 \(R=S^G\)，两数相同。若两数相同，\(\operatorname{Frac}R=\operatorname{Frac}(S^G)\)，且 \(S^G\) 在 \(R\) 上整；因多项式环 \(R\) 整闭，得到 \(S^G=R\)。

---
