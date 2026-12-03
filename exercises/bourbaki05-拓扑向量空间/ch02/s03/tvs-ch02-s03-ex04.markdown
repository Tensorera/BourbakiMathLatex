## 题面

设 A 是 E（R 上的向量空间）的非空子集，p 是 E 上的一个次线性函数。设 B 是由 $z \in E$ 中使 $\inf_{x \in A} p(x - z) \leqslant 0$ 的那些 z 所成之集；我们有 $A \subset B$，且 $\inf_{x \in A} p(x) \leqslant p(z)$ 对所有 $z \in B$ 成立；由此得 $\inf_{x \in A} p(x) = \inf_{z \in B} p(z)$。

**a)** 证明：由 $y \in \mathbf{E}$ 中使 $\inf_{z \in \mathbf{B}} p(z - y) \leqslant 0$ 的那些 y 所成之集就是集 $\mathbf{B}$。

**b)** 由 a) 推出：B 与 E 中任意仿射直线 D 的交在 D 中是闭的（证明：无论 E 的点 a、b 如何，函数 $t \rightarrow p(a + tb)$ 都在 R 中连续）。

**c)** 假设对 A 的每一对点 x、y，存在 $z \in A$ 使 $p(z - \frac{1}{2}(x + y)) \leqslant 0$。证明：对 B 的每一对点 u、v，我们有 $\frac{1}{2}(u + v) \in \mathbf{B}$（写出

$$
z - \frac {1}{2} (u + v) = \left(z - \frac {1}{2} (x + y)\right) + \frac {1}{2} (x - u) + \frac {1}{2} (y - v)
$$

其中 $x, y, z$ 属于 A）。由此推出：B 此时是凸的（利用 $b$ )）。

**d)** 在 $c$ ) 的假设下，证明：存在一个线性型 $h$（$\mathbf{E}$ 上的），使 $h(x) \leqslant p(x)$，且有 $\inf_{y \in \mathbf{A}} p(y) = \inf_{y \in \mathbf{A}} h(y)$（利用 $c$ ) 与习题 3）。

## 解答

---
