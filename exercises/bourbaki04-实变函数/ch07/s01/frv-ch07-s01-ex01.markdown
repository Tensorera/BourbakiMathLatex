## 题面

¶ 设 $g$ 是一个规则函数，且 $>0$ （在 $]0, +\infty[$ 上）。

a) 设 $u, v$ 是 $]0, +\infty[$ 上的两个递增函数，使得 $u(x + 1) - u(x) = v(x + 1) - v(x) = g(x)$ （对一切 $x > 0$ ）。证明：若 $w = u - v$ ，则

$$
\sup _ {0 <   x \leqslant y \leqslant 1} | w (y) - w (x) | \leqslant \inf _ {x > 0} g (x).
$$

（注意，对 $a \leqslant x \leqslant y \leqslant a + 1$ 有 $u(y) - u(x) \leqslant g(a)$ 。）特别地，若 $\inf_{x > 0} g(x) = 0$ ，则在一点处取给定值的方程 $u(x + 1) - u(x) = g(x)$ 的递增解至多只有一个。

b) 设 g 在 ]0, +∞[ 上递减。证明级数

$$
\varphi (x) = - g (x) + \sum_ {n = 1} ^ {\infty} (g (n) - g (x + n))
$$

在含于 ]0, +∞[ 的每个紧区间上绝对且一致收敛；若 $\lambda = \lim_{x \to +\infty} g(x)$ ，则函数 $u(x) = \varphi(x) + \lambda x$ 是方程 $u(x+1) - u(x) = g(x)$ 的一个递增解。证明：对这个方程的每个递增解 v ，有 $v(y) - v(x) \geqslant \varphi(y) - \varphi(x)$ （对 0 < x < y）。在一点处取给定值的方程 $u(x+1) - u(x) = g(x)$ 的递增解所成的集，其上（相应地，下）包络是什么？证明这个集仅由一个元素组成当且仅当 $\lambda = 0$ 。c) 证明：若 $g(x)$ 递增且 >0 （在 [0, +∞] 上），则在一点处取给定值的方程 $u(x+1) - u(x) = g(x)$ 有无穷多个递增解。d) 设 $\psi(x)$ 是在 ]0, +∞[ 上由下列条件定义的函数：$\psi(x)=0$ （对 $0\leqslant x<1$ ）；$\psi(x)=1$ （对 $1\leqslant x<2$ ）；$\psi(x)=n$ （对 $n-1+\frac{1}{n-1}\leqslant x<n+\frac{1}{n}$ ， $n\geqslant2$ ）；令 $g(x)=\psi(x+1)-\psi(x)$ 。证明 $\psi$ 是方程

$$
u (x + 1) - u (x) = g (x)
$$

使得 $u(1)=1$ 的唯一递增解。

## 解答

---
