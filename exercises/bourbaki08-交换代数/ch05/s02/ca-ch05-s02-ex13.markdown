## 题面

**第 13 题** ¶

(a) 设 K 是特征 0 的域，n 是多项式环 K[X, Y, Z] 的由 $Y^{2} - X^{2} - X^{3}$ 生成的理想。证明 n 是素的，且整环 A = K[X, Y, Z]/n 不是整闭的：若 x、y、z 是 X、Y、Z 在 A 中的像，则 A 的分式域 L 中的元素 t = y/x 在 A 上整，但不属于 A。设 $A' \supset A$ 是 L 的子环 K[x, t, z]，它在 A 上整。在 A 中考虑由 xz - y 与 $z^{2} - 1 - x$ 生成的素理想 p，以及由 x、y、z - 1 生成的极大理想 $q \supset p$。另一方面，在 A' 中考虑极大理想 $q'$，它由 x、$t + 1$ 与 z - 1 生成；证明 $q'$ 位于 q 之上，但不存在 A' 的位于 p 之上的素理想 $p' \subset q'$。（考虑一个从 $A'/pA'$ 到 K 的扩域的同态，并证明在这样的同态下 $q'$ 的像必为 0。）

**(b)** 设 $\mathbf{A}'$ 是多项式环 $\mathbf{Z}[\mathbf{X}]$ 对理想 $n$（由 2X 与 $\mathbf{X}^2 -\mathbf{X}$ 生成）的商环；设 $x$ 是 $\mathbf{X}$ 在 $\mathbf{A}'$ 中的像；$\mathbf{A}'$ 在 $\mathbf{Z}$ 上整，但数 2 是 $\mathbf{A}'$ 中的零因子。设 $q'$ 是 $\mathbf{A}'$ 的由 2 与 $x - 1$ 生成的素理想；则 $q' \cap \mathbf{Z} = 2\mathbf{Z}$；若 $p$ 是 $\mathbf{Z}$ 中的素理想 (0)，证明不存在素理想 $p' \subset q'$（含于 $\mathbf{A}'$ 且位于 $p$ 之上）。

**(c)** 设 K 是域，n 是多项式环 K[X, Y, Z] 的由 $X^{2}$、XY、XZ、YZ - Y 与 $Z^{2} - Z$ 生成的理想，A' 是商环 K[X, Y, Z]/n，x、y、z 是 X、Y、Z 在 A' 中的像，A 是 A' 的子环 K[x, y]；A 在它的全分式环中整闭，而 A' 在 A 上整。在 A 中考虑由 x 生成的素理想 p 以及由 x 与 y 生成的极大理想 q。另一方面，在 A' 中考虑由 x、y、z 生成的极大理想 $q'$；证明 $q'$ 位于 q 之上，但不存在位于 p 之上的素理想 $p' \subset q'$（方法同 (a)）。

\* 试从几何上解释 (a) 与 (c) 中的例子。 *

## 解答

**(a)** $Y^2-X^2(1+X)$ 在 $K(X,Z)[Y]$ 中不可约，因为 $1+X$ 在有理函数域中不是平方；它对 $Y$ 首一，故所得商是整环。$t=y/x$ 满足 $t^2=1+x$，故整于 $A$，且 $x=t^2-1$、$y=t(t^2-1)$ 给出 $A'=K[t,z]$。在 $t=1$ 和 $t=-1$ 固定同一 $z$ 取值，$x,y,z$ 的值分别相同，而 $t$ 的值不同，所以 $t\notin A$。

模 $\mathfrak p$ 后 $y=xz$、$x=z^2-1$，从而 $A/\mathfrak p=K[z]$，且 $x\notin\mathfrak p$。$\mathfrak q'$ 是 $(t,z)=(-1,1)$ 对应的极大理想，收缩为 $\mathfrak q$。若 $\mathfrak p'\subset\mathfrak q'$ 收缩到 $\mathfrak p$，则 $x\notin\mathfrak p'$，而 $x(z-t)=xz-y\in\mathfrak p'$，素性迫使 $z-t\in\mathfrak p'$。但 $z-t$ 在 $(-1,1)$ 处的值为 $2$，矛盾。几何上，$A$ 是结点三次曲线与直线的乘积，规范化 $A'$ 在结点上有两条分支。$\mathfrak p$ 的曲线的严格变换是 $z=t$，只通过在 $z=1$、$t=1$ 的分支；所选点 $t=-1,z=1$ 在另一分支上。

**(b)** $x^2=x$ 说明 $x$ 整，而 $x\ne0$（映到 $\mathbb F_2$ 时可取 $x=1$），所以 $2x=0$ 给出零因子。模 $\mathfrak q'$ 是 $\mathbb F_2$，故收缩确为 $(2)$。若 $\mathfrak p'\cap\mathbb Z=(0)$，则 $2\notin\mathfrak p'$，由 $2x=0$ 得 $x\in\mathfrak p'$；但 $x\notin\mathfrak q'$，矛盾。

**(c)** 用幂等元 $z$ 分解，得到
$$
A'\simeq K[x]/(x^2)\times K[y],\qquad
A=\{(a+bx,\ a+yP(y)):a,b\in K,\ P\in K[y]\}.
$$
其中 $z=(0,1)$，故 $A'=A[z]$ 整于 $A$。$A$ 的非零因子恰为 $a\ne0$ 的元素：若 $a=0$ 则它零化 $x$，若 $a\ne0$ 两分量分别为单位和非零因子。故 $A$ 的全分式环由第一分量仍为 $K[x]/(x^2)$、第二分量在 $K[y]_{(y)}$ 且两者在 $0$ 的常数相同的对组成。若这样的对整于 $A$，则其第二分量整于 $K[y]$，因后者整闭而已在 $K[y]$；结合常数相等知整个对在 $A$。故 $A$ 在全分式环中整闭。

$\mathfrak q'$ 对应第一个因子的唯一素理想，收缩为 $(x,y)=\mathfrak q$。若 $\mathfrak p'$ 收缩到 $\mathfrak p=(x)$，则 $y\notin\mathfrak p'$，而 $y(z-1)=0$ 强制 $z-1\in\mathfrak p'$，这与 $\mathfrak p'\subset\mathfrak q'$ 矛盾。几何上，$\operatorname{Spec} A$ 是直线及贴在原点的一个无穷小方向；$\operatorname{Spec}A'$ 将直线与这个双点分开。直线的泛点只在直线分量上方，不能特化到分离出的双点上。

---
