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

置 $\rho(y)=\inf_{x\in A}p(x-y)$。有 $A\subset B$ 因 $p(0)=0$。若 $z\in B$，对每个 $\varepsilon>0$ 可取 $x\in A$ 使 $p(x-z)<\varepsilon$，则 $p(x)\le p(z)+\varepsilon$，所以 $\inf_A p\le p(z)$，推出两下确界相等。

**a)** 若从 $B$ 出发再作同样的定义，显然所得集含 $B$。反过来，对其任一点 $y$ 及 $\varepsilon>0$，可取 $z\in B$ 使 $p(z-y)<\varepsilon$，再取 $x\in A$ 使 $p(x-z)<\varepsilon$，得 $p(x-y)<2\varepsilon$，故 $y\in B$。

**b)** 由次加性，两点的 $p$ 值之差由 $p$ 在它们差向量及相反向量上的值控制。特别，$p(a+tb)$ 对 $t$ 的变化由 $|t-s|\max(|p(b)|,|p(-b)|)$ 控制。若 $a+t_n b\in B$ 且 $t_n\to t$，则 $p(a+t_n b-(a+tb))\to0$；由 a) 得 $a+tb\in B$。所以截面闭。

**c)** 取 $x,y\in A$ 使 $p(x-u),p(y-v)<\varepsilon$，再取题设的 $z$。对题给的差式用次加及正齐次，得到 $p(z-(u+v)/2)<\varepsilon$，故 $(u+v)/2\in B$。重复取中点，再用连接 $u,v$ 的直线截面闭，得全线段在 $B$，所以 $B$ 凸。

**d)** 若 $\inf_A p>-\infty$，对 $B$ 应用第 3 题，取得 $h\le p$ 且 $\inf_B h=\inf_B p=\inf_A p$。因 $A\subset B$ 与 $h\le p$ 给出相反两界，$\inf_A h=\inf_A p$。若 $\inf_A p=-\infty$，任取 Hahn–Banach 给出的 $h\le p$，两下确界立即都是 $-\infty$。

---
