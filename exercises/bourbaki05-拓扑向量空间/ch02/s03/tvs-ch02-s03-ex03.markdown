## 题面

设 E 是 R 上的向量空间，p 是 E 上的一个次线性函数（II, 第 20 页）。设 A 是凸集，使 $\inf p(y) > -\infty$。

**a)** 证明：函数

$$
q (x) = \inf _ {z \in \mathrm{A}, t \geqslant 0} \left(p (x + t z) - t. \inf _ {y \in \mathrm{A}} p (y)\right)
$$

是 E 上的一个次线性函数，且 $-p(-x) \leqslant q(x) \leqslant p(x)$。b) 证明：存在 E 上的线性型 h，使 $h(x) \leqslant p(x)$ 在 E 中成立，且 $\inf_{y \in A} p(y) = \inf_{y \in A} h(y)$（取 h 满足 $h(x) \leqslant q(x)$）。

## 解答

**a)** 记 $m=\inf_{z\in A}p(z)$，这里 $A$ 非空。由次加性 $p(tz)\le p(x+tz)+p(-x)$，故 $p(x+tz)-tm\ge-p(-x)$；取 $t=0$ 得 $q\le p$。换元 $t=\lambda s$ 给出正齐次性，零点由夹界为零。任取 $s,t\ge0,u,v\in A$；若 $s+t>0$，有 $su+tv=(s+t)w$，$w\in A$。于是
$$
q(x+y)\le p(x+y+su+tv)-(s+t)m
\le p(x+su)-sm+p(y+tv)-tm .
$$
若 $s=t=0$ 也成立。两边分别取下确界，得次加性。

**b)** Hahn–Banach 从零子空间给出线性型 $h\le q\le p$。对 $z\in A$，$q(-z)\le p(0)-m=-m$（取 $t=1$），故 $h(z)\ge m$。又 $h(z)\le p(z)$，两下确界相等。

---
