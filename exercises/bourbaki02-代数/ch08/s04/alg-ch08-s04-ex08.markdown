## 题面

¶ 设 A 是左诺特环。

a) 设 x 是 A 的非零元素。证明 x 的左零化子 Ann x 不是本质的（在不具有此性质的元素中，取一个使 Ann x 极大的 x，并考虑 $Ax \cap Ann x$）。

b) 设 x 是 A 的右可约元。证明理想 Ax 是本质的（若 a 是 A 的理想且满足 $a \cap Ax = 0$，考虑理想 $a + ax + ax^{2} + \ldots$）。

c) 由 a) 与 b) 推出，A 的每个右可约元都是可约元。

d) 设 a 是 A 的一个含非幂零元素的本质左理想。证明 a 含一个可约元（设 $(x_{1},\ldots,x_{n})$ 是 a 中满足 Ann $x_{i}^{2}=$ Ann $x_{i}$ 且 $x_{i+1}\in$ Ann $x_{i}\cap\cdots\cap$ Ann $x_{1}$（对每个 $i\geqslant1$）的非零元素序列；注意 a 含诸 $Ax_{i}$ 的直和。由此推出存在这样的序列使得 $\bigcap_{i}$ Ann $x_{i}=0$；证明元素 $\sum x_{i}^{2}$ 这时是右可约的，并利用 c)）。

## 解答

以 $\operatorname{Ann}(x)=\{a:ax=0\}$ 记左零化子。“右可消去”表示右乘 $x$ 单射。只假设左诺特时，a)、c)、d) 并不成立；b) 成立。若另假设 $A$ 半素（无非零平方为零的双边理想），则四问成立，证明如下。

**a)** 反例为 $A=k[\epsilon]/(\epsilon^2)$、$x=\epsilon$，唯一非零真左理想 $(\epsilon)$ 既是 $\operatorname{Ann}(x)$ 又是本质的。

在半素情形，设有非零 $x$ 的零化子本质，按左诺特性可取这样的 $x$ 使其零化子极大。若 $\operatorname{Ann}(z)$ 本质，则对任意 $b$，$\operatorname{Ann}(bz)$ 也本质：给定非零左理想 $L$，若 $Lb=0$ 则 $L$ 已包含在其中；否则 $Lb$ 与 $\operatorname{Ann}(z)$ 有非零交，从而有非零 $a\in L$ 使 $abz=0$。此外 $\operatorname{Ann}(z)\subseteq\operatorname{Ann}(zb)$。若 $xbx\ne0$，由极大性有 $\operatorname{Ann}(xbx)=\operatorname{Ann}(x)$。本质的 $\operatorname{Ann}(bx)$ 与 $Ax$ 有非零交，取其中 $a x\ne0$，则 $a x b x=0$，推出 $a x=0$，矛盾。故 $xAx=0$，使双边理想 $AxA$ 的平方为零，与半素性矛盾。

**b)** 若 $I$ 为非零左理想且 $I\cap Ax=0$，则 $\sum_{j\ge0}Ix^j$ 是直和。事实上，在关系 $\sum_{j=0}^r a_jx^j=0$ 中，$a_j\in I$，先由 $a_0\in I\cap Ax$ 得 $a_0=0$，再右消去 $x$，归纳得各系数均零。每个 $Ix^j$ 非零，故其有限部分和给出无限严格递增链，矛盾。这说明 $Ax$ 本质。

**c)** 在半素情形，若右可消去的 $x$ 满足 $xy=0$ 且 $y\ne0$，则本质理想 $Ax\subseteq\operatorname{Ann}(y)$，与 a) 矛盾。故 $x$ 亦左可消去。

没有半素性时，令 $A=\begin{pmatrix}k[T]&k\\0&k\end{pmatrix}$，左上方 $k[T]$ 对右上方 $k$ 以 $T\mapsto0$ 作用。这是通过 $f\mapsto\operatorname{diag}(f,f(0))$ 定义的中心 $k[T]$ 上的有限模，故左诺特。$x=\operatorname{diag}(T,1)$ 右可消去，却左零化任意纯右上元素。

**d)** 无半素性时，取普通上三角矩阵环 $T_2(k)$ 与 $I=kE_{11}+kE_{12}$。$I$ 为左正则模的底座、含非幂零元 $E_{11}$，且本质（也可直接看任一非零矩阵可左乘而得到非零第一行矩阵）。对任何 $u\in I$ 有 $E_{22}u=0$，故无可消去元。

在半素情形，先证每个非零左理想都含非幂零元。若 $I$ 是非零诣零左理想，取非零 $z\in I$ 使 $\operatorname{Ann}(z)$ 在这些零化子中极大。对任意 $b$，$bz$ 幂零。若 $zbz\ne0$，取最小 $m\ge2$ 使 $z(bz)^m=0$。非零的 $w=z(bz)^{m-1}\in I$ 满足 $\operatorname{Ann}(w)=\operatorname{Ann}(z)$，但 $(zb)w=0$，推出 $zbz=0$，矛盾。因此 $zAz=0$，被半素性排除。

现在取题中本质左理想 $\mathfrak a$。若已选有限个 $x_i$ 而 $L=\bigcap_i\operatorname{Ann}(x_i)\ne0$（空交取 $A$），则 $\mathfrak a\cap L$ 为非零左理想，按上述事实取其非幂零元 $z$。$z$ 的各正整数幂的左零化子链平稳，所以取适当正整数幂 $x$，有 $\operatorname{Ann}(x^2)=\operatorname{Ann}(x)$。同时 $x\in\mathfrak a\cap L$，可作为下一项。各 $Ax_i$ 的和为直和：对任何有限关系先右乘 $x_1$，后面的 $x_i$ 都零化 $x_1$，于是 $a_1x_1^2=0$ 蕴含 $a_1x_1=0$，逐项重复。左诺特性排除无限个非零直和因子，所以有限步得到 $\bigcap_i\operatorname{Ann}(x_i)=0$。若 $b\sum_i x_i^2=0$，由直和知每个 $bx_i^2=0$，故 $b=0$。因此 $\sum_i x_i^2\in\mathfrak a$ 右可消去，由 c) 也左可消去。

---
