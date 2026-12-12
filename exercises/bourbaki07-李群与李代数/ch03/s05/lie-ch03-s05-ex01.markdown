## 题面

**第 1 题**

假设 $\mathbf{K} = \mathbf{R}$. 设 $r$ 是一个 $\geqslant 1$ 的整数或 $\infty$. C＾r 类的群是一个集合 $\mathbf{C}^r$$\mathbf{G}$, 它具有群结构和 $\mathbf{C}^r$ 类流形结构, 并且从 $(x,y)\mapsto xy^{-1}$$\mathbf{G}\times \mathbf{G}$ 到 $\mathbf{G}$ 的映射  是 $\mathbf{C}^r$ 类的.

**(a)** 以下设 $r \geqslant 2$. 将 e 的一个邻域识别为 Banach 空间的一个邻域. 令 $e$$G$$xy = P(x, y)$, 其中 P 是在 $P$$C^2$$(0, 0)$ 的一个开邻域上定义的 C＾2 类映射. 令

$$
\left(\mathrm{D} _ {1} \mathrm{D} _ {2} \mathrm{P}\right) (0, 0) = \mathrm{B}.
$$

证明

$$
x y = x + y + \mathrm{B} (x, y) + | x | | y | o (1)
$$

当 $(x,y)\to (0,0)$ 时成立. (使用带积分余项的二阶展开.)

**(b)** 证明

$$
\begin{array}{c} x ^ {- 1} = - x + \mathrm{B} (x, x) + | x | ^ {2} o (1) \\ x y x ^ {- 1} = y + \mathrm{B} (x, y) - \mathrm{B} (y, x) + | x | | y | o (1) \\ x ^ {- 1} y ^ {- 1} x y = \mathrm{B} (x, y) - \mathrm{B} (y, x) + | x | | y | o (1) \end{array}
$$

当 $(x,y)$ 趋于 $(0,0)$ 时成立.

## 解答

**(a)** 在单位坐标中 $P(x,0)=x$、$P(0,y)=y$。沿两个线段各应用一次微积分基本定理，得到
$$
P(x,y)-x-y
=\int_0^1\int_0^1 D_1D_2P(sx,ty)(x,y)\,ds\,dt.
$$
由混合二阶导数在 $(0,0)$ 连续，减去 $B(x,y)$ 后，范数不超过 $\|x\|\|y\|$ 乘以趋零的算子范数上界，得到题式。

**(b)** 写 $J(x)=x^{-1}$。由 $P(x,J(x))=0$ 首先得 $DJ(0)=-1$，故 $J(x)=-x+o(\|x\|)$。在 (a) 的式子中代回 $P(x,J(x))=0$，可得
$J(x)=-x+B(x,x)+\|x\|^2o(1)$。

对共轭和交换子，可先按二阶 Taylor 多项式计算混合项：令 $P(u,v)=u+v+B(u,v)$、$J(u)=-u+B(u,u)$，只保留次数至多二。计算 $P(P(x,y),J(x))$ 得
$y+B(x,y)-B(y,x)$；再计算 $P(P(P(J(x),J(y)),x),y)$ 得 $B(x,y)-B(y,x)$。这两式分别是原 $C^2$ 映射的二阶 Taylor 多项式。共轭减去 $y$ 和群交换子本身均在 $x=0$ 或 $y=0$ 时恒零，故可各自再应用 (a) 的双积分余项论证；它们的误差是 $\|x\|\|y\|o(1)$，而不只是总范数的平方级。于是得到全部三式。

---
