## 题面

**第 18 题**

设 K 是一个域，f = g/h 是二元不定元的有理函数域 $\mathrm{K}(\mathrm{U}, \mathrm{V})$ 中的元素，其中 g、h 是 $\mathrm{K}[\mathrm{U}, \mathrm{V}]$ 中互素的两个多项式。证明在有理函数域

$$
\mathrm{K} \left(\mathrm{X} _ {1}, \mathrm{Y} _ {1}, \dots , \mathrm{X} _ {n}, \mathrm{Y} _ {n}\right)
$$

在含有 $2n$ 个不定元的有理函数域中，行列式 $\operatorname{det}(f(\mathbf{X}_i, \mathbf{Y}_j))$ 等于：

$$
\left(\prod_ {i, j} h \left(\mathrm{X} _ {i}, \mathrm{Y} _ {j}\right)\right) ^ {- 1} \mathrm{V} \left(\mathrm{X} _ {1}, \dots , \mathrm{X} _ {n}\right) \mathrm{V} \left(\mathrm{Y} _ {1}, \dots , \mathrm{Y} _ {n}\right) \mathrm{F} \left(\mathrm{X} _ {1}, \mathrm{Y} _ {1}, \dots , \mathrm{X} _ {n}, \mathrm{Y} _ {n}\right)
$$

其中 F 是  中的多项式， $K[X_{1}, Y_{1}, \ldots, X_{n}, Y_{n}]$是 V$V(X_{1}, \ldots, X_{n})$andermonde 行列式（《代数》第三章，§ 6，第 4 节）。考虑 f = 1/(U + V) 的特殊情形（$f = 1/(U + V)$“Cauchy 恒等式”）。

## 解答

设 $H=\prod_{i,j}h(X_i,Y_j)$，清分母后的
$$
D=H\det(f(X_i,Y_j))
$$
是多项式。将 $X_i$ 置为 $X_{i'}$ 后，行列式有两行相同，故 $D$ 的该专门化为零（可在专门化后的有理函数域中先计算，分母仍非零）。因此 $X_{i'}-X_i$ 整除 $D$。同理 $Y_{j'}-Y_j$ 整除 $D$。这些一次因子两两不相伴，故它们的积 $V(X)V(Y)$ 整除 $D$，得到题中公式。这一论证也适用于特征 $2$。

若 $f(U,V)=1/(U+V)$，则展开 $D$ 得其总次数至多 $n^2-n$，恰是 $V(X)V(Y)$ 的次数。因此商为常数。清分母后代入 $Y_i=-X_i$，除恒等置换项外的每项都含某个 $X_i+Y_i=0$；恒等置换项给出
$$
\prod_{i\ne j}(X_i-X_j)=(-1)^{n(n-1)/2}V(X)^2=V(X)V(-X).
$$
所以常数为 $1$，即 Cauchy 恒等式。

---
