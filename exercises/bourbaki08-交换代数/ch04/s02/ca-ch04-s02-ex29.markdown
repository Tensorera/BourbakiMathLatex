## 题面

**第 29 题** ¶

设 A 是强 Lasker 环（习题 28）。

**(a)** 设 $\mathfrak{a}, \mathfrak{b}$ 是 $\mathbf{A}$ 的两个理想，$\mathfrak{ab} = \bigcap_{i=1}^{n} q_i$ 是 $\mathfrak{ab}$ 在 $\mathbf{A}$ 中的一个既约准素分解，$\mathfrak{c}$ 是诸 $q_i$ （其根不含 $\mathfrak{b}$ 者）的交；证明 $\mathfrak{a} \subset \mathfrak{c}$ （若 $q_i$ 的根 $p_i$ 不含 $\mathfrak{b}$ ，且 $x \in \mathfrak{b}$ 而 $x \notin p_i$ ，考虑乘积 $ax$ ）。

**(b)** 由 (a) 推出：存在三个理想 $\mathfrak{a}', \mathfrak{b}', \mathfrak{c}$ 及一个整数 $s > 0$ ，使得 $\mathfrak{a}^s \subset \mathfrak{a}', \mathfrak{b}^s \subset \mathfrak{b}', (\mathfrak{a} + \mathfrak{b})^s \subset \mathfrak{c}$ ，且

$$
a b = a ^ {\prime} \cap b = a \cap b ^ {\prime} = a \cap b \cap c.
$$

**(c)** 证明对 A 的理想的每个有限族 $(\mathfrak{a}_k)$ ，存在整数 $m > 0$ 使 $\bigcap_{k} \mathfrak{a}_k^m \subset \prod_{k} \mathfrak{a}_k$ （应用 (b)，对理想 $\mathfrak{a}_k$ 的个数作归纳论证）。

**(d)** 对每个理想 $\mathfrak{a}$ （$\mathbf{A}$ 的），证明交 $\mathfrak{b} = \bigcap_{n=1} \mathfrak{a}^n$ 是由那些 $x \in \mathbf{A}$ （满足 $x \in x\mathfrak{a}$ ）组成的理想（把 (b) 应用于乘积 $(\mathbf{A}x)\mathfrak{a}$ ）。由此推出 $\mathfrak{b}$ 是 $\{0\}$ （对 $\{0\}$ 的一个既约准素分解而言）的其根与 $1 + \mathfrak{a}$ 相交的那些准素分量的交。

**(e)** 由 (d) 推出，对每个素理想 $\mathfrak{p}$ （$\mathbf{A}$ 的），符号幂 $\mathfrak{p}^{(n)}$ （习题 18 (b)）对 $n\in\mathbf{N}$ 的交是由那些 $x\in\mathbf{A}$ （满足 $x\in x\mathfrak{p}$ ）组成的理想（考虑环 $\mathbf{A}_{\mathfrak{p}}$ ）。

## 解答

**(a)** 对该类分量 $q_i$，选 $x\in\mathfrak b\setminus p_i$。任一 $a\in\mathfrak a$ 满足 $ax\in\mathfrak a\mathfrak b\subseteq q_i$；由准素性，得 $a\in q_i$。对这些 $i$ 取交。

**(b)** 令 $\mathfrak a'$ 为所有根包含 $\mathfrak a$ 的分量之交，$\mathfrak b'$ 同理；令 $\mathfrak c$ 为根同时包含二者的分量之交。所有根至少包含两理想之一。对不包含 $\mathfrak a$ 的根，(a) 的交换版本给 $\mathfrak b\subseteq q_i$，故 $\mathfrak a'\cap\mathfrak b=\mathfrak a\mathfrak b$；交换同得第二式。对仅包含一方的根，(a) 又给该方包含在对应分量内，故 $\mathfrak a\cap\mathfrak b\cap\mathfrak c=\mathfrak a\mathfrak b$。每个分量皆强准素，由第 28 题 (e)；取各指数的共同上界 $s$，即有题定三个幂包含。

**(c)** 两理想时由 (b)，$\mathfrak a^s\cap\mathfrak b^s\subseteq\mathfrak a'\cap\mathfrak b=\mathfrak a\mathfrak b$。对更多理想，先对前 $r-1$ 个的积和最后一个用两理想情形，得到指数 $s$。再对前 $r-1$ 个理想的 $s$ 次幂用归纳，得 $\bigcap_{i<r}\mathfrak a_i^{s t}\subseteq\prod_{i<r}\mathfrak a_i^s$。取 $m=s t$、$t\ge1$，再交最后一项，即得所求。

**(d)** 若 $x\in\bigcap_n\mathfrak a^n$，对 $(x)\mathfrak a$ 用 (b)，可写它为 $(x)\cap\mathfrak a'$，其中 $\mathfrak a^s\subseteq\mathfrak a'$。故 $x$ 属于该积，即 $x\in x\mathfrak a$。反之若 $x=xa$、$a\in\mathfrak a$，反复相乘得 $x=xa^n\in\mathfrak a^n$。这说明交是零理想关于 $1+\mathfrak a$ 的饱和，因为 $x=xa$ 等价于 $(1-a)x=0$。按第 20 题，公式中应保留根**不交** $1+\mathfrak a$ 的分量；和该集合相交的分量被饱和消去。题面相交方向颠倒。

**(e)** 切确的一般结论为
$$
\bigcap_{n\ge1}\mathfrak p^{(n)}
=\ker(A\to A_\mathfrak p)
=\{x:\exists s\notin\mathfrak p,\ sx=0\}.
$$
因为 $A_\mathfrak p$ 仍强 Lasker，$1+\mathfrak p A_\mathfrak p$ 中的元素都是单位，由 (d) 得其极大理想普通幂的交为零，再把各幂收缩就得上式。题列 $x\in x\mathfrak p$ 一般偏强，因为它只允许 $1+\mathfrak p$ 中的元素零化。例取 Noether 局部环 $A=k[X,Y]_{(X,Y)}/(XY)$，$\mathfrak p=(x)$，$x,y$ 为典范像。$x\ne0$ 被 $y\notin\mathfrak p$ 消去，故在全部符号幂内。但 $1+\mathfrak p$ 均为单位，$x\notin x\mathfrak p$。若 $\mathfrak p$ 极大，或在 $A_\mathfrak p$ 中理解 $x\in x\mathfrak p A_\mathfrak p$，两表述才相同。

---
