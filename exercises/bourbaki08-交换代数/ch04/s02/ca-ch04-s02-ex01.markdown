## 题面

**第 1 题**

**(a)** 证明在 Noether 多项式环 $\mathbf{A} = \mathbf{Z}[\mathbf{X}]$ （$\mathbf{Z}$ 上一个未定元）中，理想 $m = 2A + AX$ 是极大的，而理想 $q = 4A + AX$ 是 m-准素的，但不等于 $m$ 的任何幂。

**(b)** 在 Noether 环 $\mathbf{B} = \mathbf{Z}[2\mathbf{X},\mathbf{X}^2,\mathbf{X}^3] \subset \mathbf{A}$ 中，证明理想 $\mathfrak{p} = 2\mathrm{BX} + \mathrm{BX}^2$ 是素的，但 $\mathfrak{p}^2$ 不是 $\mathfrak{p}$ -准素的，尽管它的根等于 $\mathfrak{p}$ 。

**(c)** 设 $\mathbf{K}$ 是交换域，$\mathbf{A}$ 是 $\mathbf{K}[\mathbf{X},\mathbf{Y},\mathbf{Z}]$ 模由 $Z^2 -\mathbf{XY}$ 生成的理想所得的商环；设 $x,y,z$ 是 $\mathbf{X},\mathbf{Y},\mathbf{Z}$ 在 $\mathbf{A}$ 中的典范像。证明 $\mathfrak{p} = \mathbf{A}x + \mathbf{A}z$ 是素的，$\mathfrak{p}^2$ 不是准素的，且 $\mathfrak{p}^2 = \mathfrak{a}\cap \mathfrak{b}^2$ 是 $\mathfrak{p}^2$ 的一个准素分解，其中 $\mathfrak{a} = \mathbf{A}x$ ，$\mathfrak{b} = \mathbf{A}x + \mathbf{A}y + \mathbf{A}z$ 。

## 解答

**(a)** $A/\mathfrak m=\mathbb F_2$，故 $\mathfrak m$ 极大；$A/\mathfrak q=\mathbb Z/4$，其唯一素理想为 $(2)$，故 $\mathfrak q$ 为 $\mathfrak m$-准素。$\mathfrak q\ne\mathfrak m$（它不含 $2$），而对 $n\ge2$，$X\notin\mathfrak m^n$（例如将系数模 $2$，$\mathfrak m^n$ 的像为 $(X^n)$）。故 $\mathfrak q$ 不等于任何幂。

**(b)** 原式中的 $\mathfrak p=(2X,X^2)B$ 实际并不素。$B$ 的一次部分为 $2\mathbb Z X$，次数至少 $2$ 的每个齐次部分为 $\mathbb Z X^d$，故 $\mathfrak p$ 的三次部分为 $2\mathbb Z X^3$。因此 $X^3+\mathfrak p\ne0$，但 $X^6\in\mathfrak p$，证明非素。$\sqrt{\mathfrak p}=\mathfrak p'=(2X,X^2,X^3)B$，因为补上这个幂零元后商为 $\mathbb Z$，所以 $\sqrt{\mathfrak p^2}=\mathfrak p'$，而不是原式的 $\mathfrak p$。把题首理想改成 $\mathfrak p'$ 即得预期例子：它素，但 $(\mathfrak p')^2$ 的二次部分仅 $4\mathbb Z X^2$，故 $X^2$ 不在其内，而 $4X^2=(2X)^2$ 在其内且 $4\notin\mathfrak p'$。因此平方不准素。同一见证也说明原来 $\mathfrak p^2$ 非准素。

**(c)** $A/(x,z)=K[y]$，故 $\mathfrak p$ 素。在分次环 $A$ 中，$\mathfrak b^2$ 由全体次数至少二的部分组成，故 $(x)\cap\mathfrak b^2=x\mathfrak b$（乘 $x$ 时一次部分只来自常数系数）。因为 $xy=z^2$，$x\mathfrak b=(x^2,xz,z^2)=\mathfrak p^2$。$A/(x)=K[y,z]/(z^2)$ 中，任何不在 $(z)$ 内的元素乘法单射，可比较 $1,z$ 的 $K[y]$ 系数；故 $(x)$ 为 $\mathfrak p$-准素。$\mathfrak b^2$ 的根为极大的 $\mathfrak b$，也准素，给出分解。最后 $x\notin\mathfrak p^2$、$y\notin\sqrt{\mathfrak p^2}=\mathfrak p$，但 $yx=z^2\in\mathfrak p^2$，所以平方本身不准素。

---
