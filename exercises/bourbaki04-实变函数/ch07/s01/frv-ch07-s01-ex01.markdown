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

a) 令 \(w=u-v\)，则 \(w\) 是 \(1\)-周期函数。在任意 \([a,a+1]\) 上，若 \(s\le t\)，单调性给出 \(0\le u(t)-u(s)\le g(a)\)，对 \(v\) 同样，故 \(|w(t)-w(s)|\le g(a)\)。任意 \(0<x\le y\le1\) 都可分别平移整数，把两点移入 \([a,a+1]\)；绝对值允许这两个代表次序交换。对 \(a>0\) 取下确界。若该下确界为零，\(w\) 恒定，定值条件就决定它。

b) 在 \(0<x\le m\)（\(m\) 为正整数）时，
\[
0\le g(n)-g(n+x)\le g(n)-g(n+m).
\]
右边级数因望远镜相消而收敛，故有绝对及局部一致收敛。逐项知 \(\varphi\) 递增，级数移位给出 \(\varphi(x+1)-\varphi(x)=g(x)-\lambda\)，所以 \(u=\varphi+\lambda x\) 是递增解。若 \(v\) 任一递增解，\(0<x<y\)，则
\[
v(y)-v(x)\ge \sum_{j=0}^{N-1}(g(x+j)-g(y+j)),
\]
因为它与右边之差为 \(v(y+N)-v(x+N)\ge0\)。令 \(N\to\infty\)，右边趋于 \(\varphi(y)-\varphi(x)\)。因此所有递增解恰为 \(\varphi+w\)，其中 \(w\) 递增且 \(w(x+1)-w(x)=\lambda\)。

若规定解在 \(x_0\) 的值为 \(v_0\)，记 \(c=v_0-\varphi(x_0)\)。单调性与差分关系给出下、上包络
\[
\varphi(x)+c+\lambda\lfloor x-x_0\rfloor,\qquad
\varphi(x)+c+\lambda\lceil x-x_0\rceil .
\]
若取整后的比较点不在正半轴内，先将所比较的点同时向右平移充分大的整数，再用差分关系平移回去。这两函数本身都是解，所以界均达到。夹逼在 \(\lambda=0\) 时给唯一性，在 \(\lambda>0\) 时两包络有不同值。

c) 任取 \(0\le\theta\le g(0)\)，先在 \(0\le t<1\) 取 \(v_\theta(t)=\theta t\)，再定义
\[
v_\theta(n+t)=\theta t+\sum_{j=0}^{n-1}g(j+t)\qquad(n\in\mathbb N).
\]
在每个单位区间上随 \(t\) 递增。到右端的左极限至多为 \(\theta+\sum_{j=1}^{n}g(j)\)，而在右端取 \(\sum_{j=0}^{n}g(j)\)，故没有向下跳跃。定义直接给出差分方程。按所需初值各自加常数；不同 \(\theta\) 在初始区间斜率不同，仍是不同解。

d) \(\psi\) 递增且满足所给差分。若 \(u\) 为另一递增解，令 \(w=u-\psi\)，它是 \(1\)-周期函数。对每个 \(0<x\le y\le1\)，充分大的整数 \(n\) 满足 \(1/n\le x\)，此时 \(\psi(n+x)=\psi(n+y)=n+1\)。由 \(u\) 的单调性得 \(w(x)\le w(y)\)。另一方面，对 \(0<x<1\)，\(\psi(1)=\psi(1+x)=1\)，故 \(w(1)\le w(1+x)=w(x)\)。所以 \(w\) 恒为 \(w(1)=0\)。

---
