## 题面

**第 7 题**

设 K 为域，v 为 K 上的离散赋值，且 K 关于 $T_{v}$ 完备；令 A 与 p 分别表示 v 的环与理想，U = A - p 表示 A 的可逆元所成的集合。令 u 为 K 到 K 的一个子域上的同构。

**(a)** 证明  且 $u(\mathfrak{p}) \subset \mathbf{A}$。（为证明第一点，注意对所有 $u(\mathbf{U}) \subset \mathbf{U}$，当 n > 0 与 v 的剩余域的特征互素时，方程 $z \in \mathfrak{p}$ 由 Hensel 引理在 $x^n = 1 + z$ 中有解；若 $\mathbf{A}$，则推出整数 $n > 0$$v$$v(u(z)) < 0$ 将被每个与 v 的剩余域的特征互素的整数 $v(u(z))$ 整除。然后由第一点推出第二个断言。）$n > 0$$v$ 整除。然后由第一点推出第二个断言。）

**(b)** 从 (a) 推出：或者 ，或者 u 连续（考虑 v 的一个统一化元在 u 下的像）。$u(\mathbf{K}^*) \subset \mathbf{U}$$u$$u$$v$，或者 u 连续（考虑 v 的一个统一化元在 u 下的像）。

**(c)** 给出一个代数闭域 $\Omega$ 的例子，使得取 $\mathbf{K} = \Omega((\mathbf{X}))$ 时，$\mathbf{K}$ 同构于 $\mathbf{K}$ 的一个包含于 $\mathbf{U} \cup \{0\}$ 的子域（参见代数，第 V 章 § 5，习题 13）。

## 解答

**(a)** 写 $p$ 为剩余特征（若为零，则无整除限制）。对 $z\in\mathfrak p$ 和每个正整数 $n$（$p>0$ 时要求 $p\nmid n$），方程 $Y^n=1+z$ 在剩余域中有单根 $1$；由完备性和 Hensel 引理，它在 $A$ 中有根。若 $v(u(z))<0$，则 $v(1+u(z))=v(u(z))$，而 $1+u(z)=u(Y)^n$，故非零整数 $v(u(z))$ 被所有这些 $n$ 整除，矛盾。于是 $u(\mathfrak p)\subset A$。取一致化元 $\pi$。若 $e\in U$，则 $\pi e^m\in\mathfrak p$ 对任何 $m\in\mathbb Z$ 成立，故 $v(u(\pi))+m v(u(e))\ge0$ 对所有 $m$ 成立，迫使 $v(u(e))=0$。

**(b)** 因 $K^\times=\pi^\mathbb Z U$，对一切 $x\ne0$ 有 $v(u(x))=v(u(\pi))\,v(x)$。系数为零时所有像皆为单位，为正时此公式证明连续性。

**(c)** 取 $\Omega=\mathbb C$。$\mathbb C((X))$ 的基数为连续统，而 $\mathbb C/\mathbb Q$ 的超越次数为连续统。因此可将前者的超越基单射到后者的超越基，再利用 $\mathbb C$ 代数闭把有理函数域嵌入延拓到整个代数扩张 $\mathbb C((X))$。把得到的像视作 Laurent 级数域中的常数，所有非零像都落在 $U$。

---
