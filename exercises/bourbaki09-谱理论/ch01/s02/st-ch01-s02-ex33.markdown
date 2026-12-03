## 题面

设 A 为 C 上的交换幺 Banach 代数。假设 A 的每个闭理想 I 都是有限生成的（即存在 $n \in N$ 与 $x_{1}, \ldots, x_{n} \in A$，使得 $I = Ax_{1} + \cdots + Ax_{n}$）。

**a)** A 的每个理想 I 都是闭的。（写 $\bar{\mathrm{I}} = \mathrm{A}x_{1} + \dots +\mathrm{A}x_{n}$，其中 $x_{1},\ldots ,x_{n}$ 属于 A。设 $(x_{ip})_{p\geqslant 1}$ 是 I 中趋于 $x_{i}$ 的元素序列。对每个 $(y_{1},\ldots ,y_{n})\in \mathrm{A}^{n}$ 与每个 $p\geqslant 1$，令

$$
\begin{array}{c} \varphi (y _ {1}, \ldots , y _ {n}) = x _ {1} y _ {1} + \dots + x _ {n} y _ {n} \in \bar {\mathrm{I}} \\ \varphi_ {p} (y _ {1}, \ldots , y _ {n}) = x _ {i p} y _ {1} + \dots + x _ {n p} y _ {n} \in \mathrm{I}. \end{array}
$$

我们有 $\varphi\in\mathcal{L}(A^{n},\bar{I})$、$\varphi_{p}\in\mathcal{L}(A^{n},\bar{I})$，且 $\|\varphi-\varphi_{p}\|$ 随 $p$ 趋于 $+\infty$ 而趋于 0，并且 $\varphi$ 是满射的。借助 $\varphi_{p}$ 当 $p$ 充分大时的满射性（考虑 $\varphi$ 与 $\varphi_{p}$ 的转置），推出 I = $\bar{I}$。

**b)** 若 A 是整环，则 $A = C \cdot 1$。（利用 a) 与习题 15。）

**c)** 若 A 中唯一的幂零元是 0，则存在整数 $n \geqslant 0$ 使 A 同构于 $\mathbf{C}^n$。（由于 A 是 Noether 的，$\{0\}$ 是素理想 $\mathfrak{p}_1, \ldots, \mathfrak{p}_m$ 的交；由 $a$) 知它们都是闭的；而代数 $\mathrm{A}/\mathfrak{p}_i$ 同构于 $\mathbf{C}$（据 $b$）。）

**d)** 我们有 $\dim_{\mathbf{C}}\mathrm{A} < +\infty$。（设 N 为 A 的幂零元全体，它是 A 的一个（闭）理想。于是由 $\dim (\mathrm{A / N}) < +\infty$) 有 $c$。由于 N 是有限生成理想，故对充分大的 $\mathrm{N}^n = 0$ 有 $n$。最后，每个 $\mathrm{N}^i /\mathrm{N}^{i + 1}$ 都是 A/N 上的有限生成模，故 $\dim (\mathrm{N}^i /\mathrm{N}^{i + 1}) < +\infty$。）

## 解答

a) 由给定生成元得到连续满射 $\varphi:A^n\to\bar I$，开映射定理给常数 $C$，使每个 $z$ 有原像范数 $\le C\|z\|$。当 $\|\varphi_p-\varphi\|<1/(2C)$ 时，可依次用 $\varphi$ 原像逼近等式 $\varphi_p y=z$，每次余差至多前次一半。各原像组成的修正级数在 $A^n$ 收敛，和是 $\varphi_p$ 的原像，故 $\varphi_p$ 满射。而其像在 $I$，所以 $I$ 闭。

b) 取非零 $x$。乘法单射，像为闭理想，开映射定理给在其像上的有界逆。因此非零元不为拓扑零因子，习题 15 给结论。

c) a) 与假设给所有理想有限生成，故 $A$ Noether。有限个极小素理想的交为幂零根，即为零。各素商是 Banach 整环且继承理想有限生成，应用 b) 得是 $\mathbb C$，因此这些互异素理想都是极大并两两互素。中国剩余定理给有限直积。

d) 幂零根 $N$ 有限生成，各生成元幂零，交换性使 $N^m=0$ 对充分大 $m$ 成立。由 c)，$A/N$ 有限维。每个 $N^j/N^{j+1}$ 是有限生成的 $A/N$-模，故有限维，沿有限过滤相加即得。

---
