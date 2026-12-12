## 题面

**第 2 题**

**(a)** 在域 K 上两个未定元的因子分解多项式整环 K[X, Y] 中，给出两个主理想 a, b 的例子，使 $a + b$ 不是除性的。

**(b)** 设 K 是域 $\mathbf{Q}(\mathbf{X})$ （Q 上一个未定元的有理函数域）的二次扩张，它由对 $\mathbf{Q}(\mathbf{X})$ 添加多项式 $Y^{2}-2X\in\mathbf{Q}(\mathbf{X})[\mathbf{Y}]$ 的一个根 y 而得到。设 A 是 K 的由 Z、X 与 y 生成的子环；A 是整闭 Noether 整环。证明 $p=AX+Ay$ 是高 1 的素理想，但 $p^{2}$ 不是除性的（证明 $X^{-1}p^{2}$ 是严格包含 p 的素理想）。此外 $p.(A:p)\neq A$ 。

**(c)** 设 A 是整闭 Noether 局部整环，其极大理想 m 的高不是 $\leqslant1$ ；设 p 是 A 的高 1 素理想；对每个整数 i > 0 ，令 $a_{i} = p + m^{i}$ ；证明 $\text{div}\left(\bigcap_{i} a_{i}\right)$ 异于 $\text{sup}(\text{div}(a_{i}))$ 。

## 解答

**(a)** 取 $\mathfrak a=(X)$、$\mathfrak b=(Y)$。在唯一分解整环 $K[X,Y]$ 中，$(X,Y)$ 在每个高度一素理想处局部化均为单位理想（没有不可约元整除二者），故它的除性包是全环，而 $(X,Y)$ 为真理想。

**(b)** $A$ 可写为 $\mathbb Z[X,y]/(y^2-2X)$。它确是整环，因为等式对 $y$ 首一且在 $\mathbb Q(X)$ 上不可约。正常性也可由 Serre 判据看出：它是超曲面，满足 $S_2$。倒置 $2$ 后为 $\mathbb Z[1/2,y]$；包含 $2$ 的唯一高度一素理想是 $(2,y)$，在其局部环中 $X$ 可逆，$2=y^2/X$，故极大理想由 $y$ 生成，是离散赋值环。于是也有 $R_1$。

$\mathfrak p=(X,y)$ 的商为 $\mathbb Z$，故素；在 $2$ 可逆的子环中它由 $y$ 生成，故高为一。又
$$
\mathfrak p^2=X(X,y,2)=X\mathfrak m,\qquad \mathfrak m=(2,X,y).
$$
$\mathfrak m$ 是严格包含 $\mathfrak p$ 的极大理想。因此 $\mathfrak m$ 不在任何高度一素理想中，除性包为 $A$，故 $\mathfrak p^2$ 的除性包为 $AX$，严格大于 $\mathfrak p^2$。若 $z\in A:\mathfrak p$，令 $u=zX\in A$。$uy\in XA$，而 $A/(X)=\mathbb Z[y]/(y^2)$ 中 $y$ 的零化子为 $(y)$，故 $u\in\mathfrak p$。反过来 $X^{-1}\mathfrak p$ 乘 $\mathfrak p$ 等于 $\mathfrak m\subset A$。所以 $A:\mathfrak p=X^{-1}\mathfrak p$，且 $\mathfrak p(A:\mathfrak p)=\mathfrak m\ne A$。

**(c)** $\mathfrak a_i$ 的根为 $\mathfrak m$，与题设的高度一素理想都不同，故 $\mathfrak a_i$ 在所有高度一处都是单位理想，从而 $\operatorname{div}(\mathfrak a_i)=0$。但在 Noether 局部环 $A/\mathfrak p$ 中，极大理想诸幂的交为零（Krull 交定理），故 $\bigcap_i\mathfrak a_i=\mathfrak p$。它给出非零的素除子，因而不同于这些零除子的上确界。

---
