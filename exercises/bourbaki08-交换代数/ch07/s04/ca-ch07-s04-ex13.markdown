## 题面

**第 13 题**

设 $k$ 为域，$A$ 为多项式环 $k[X, Y]$。

**(a)** 设 $m$ 为极大理想 $AX + AY$（在 $A$ 中）；证明存在从 $m$ 到 $A$ 的伪同构，但不存在从 $A$ 到 $m$ 的伪同构。

**(b)** 设 $\mathfrak{m}'$ 为极大理想 $\mathbf{A}(\mathbf{X} - 1) + \mathbf{A}\mathbf{Y}$（在 $\mathbf{A}$ 中）；证明 $c(\mathfrak{m}) = c(\mathfrak{m}') = 0$，但既不存在从 $\mathfrak{m}$ 到 $\mathfrak{m}'$ 的伪同构，也不存在从 $\mathfrak{m}'$ 到 $\mathfrak{m}$ 的伪同构。

**(c)** 设 $\mathfrak{p} = \mathbf{AX}$，$\mathfrak{q} = \mathbf{AY}$，它们是高度为 1 的素理想。在 A-模 $\mathbf{L} = \mathbf{A}^2$ 中考虑子模 $\mathbf{M} = \mathfrak{pe}_1 \oplus \mathfrak{qe}_2$ 与 $\mathbf{N} = \mathbf{Ae}_1 \oplus \mathfrak{pqe}_2$（$e_1, e_2$ 为 $\mathbf{L}$ 的典范基的向量）。证明 $\mathbf{M}$ 与 $\mathbf{N}$ 同构，且存在从 $\mathbf{L} / \mathbf{M}$ 到 $\mathbf{L} / \mathbf{N}$ 的伪同构以及从 $\mathbf{L} / \mathbf{N}$ 到 $\mathbf{L} / \mathbf{M}$ 的伪同构，但不存在从 $\mathbf{L}$ 到自身、把 $\mathbf{M}$ 映到 $\mathbf{N}$ 或把 $\mathbf{N}$ 映到 $\mathbf{M}$ 的伪同构（注意，借助命题 10，从 $\mathbf{L}$ 到自身的伪同构必然是 $\mathbf{L}$ 的自同构）。

## 解答

**(a)** 包含 $\mathfrak m\hookrightarrow A$ 在所有高度一局部环上都是同构，因为任何高度一素理想都不同时包含 $X,Y$。反之 $A\to\mathfrak m$ 由 $f\in\mathfrak m$ 的像确定。若为伪同构，$f$ 必在每个高度一局部环中为单位，即没有不可约因子，故为 $A$ 的单位，与 $f\in\mathfrak m$ 矛盾。

**(b)** 同样 $\mathfrak m,\mathfrak m'$ 的除子都是零，所以它们的类为零。任一非零同态 $\mathfrak m\to\mathfrak m'$ 在分式域上是乘以某个 $t\in K^\times$；若为伪同构，则每个高度一处 $tA_{\mathfrak p}=A_{\mathfrak p}$，于是 $t\in A^\times$。但 $\mathfrak m\not\subset\mathfrak m'$，故无此同态。交换两理想亦同。

**(c)** $M,N$ 都自由秩二。$L/M\simeq A/(X)\oplus A/(Y)$，$L/N\simeq A/(XY)$。从前者到后者取 $(a,b)\mapsto Ya+Xb$，从后者到前者取两个自然约化映射。每个映射在高度一处均是同构，因为在 $(X)$ 处 $Y$ 可逆，在 $(Y)$ 处 $X$ 可逆，其余处源与靶皆为零。因此两者都为伪同构。$L$ 的伪自同构的行列式在每个高度一处为单位，因此本身为单位，给出 $L$ 的自同构。若它把 $M$ 映到 $N$ 或反之，将诱导两个商的同构。然而在 $(X,Y)$ 处取剩余域纤维，两商分别有维数二和一，所以无此自同构。

---
