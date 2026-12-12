## 题面

**第 9 题** ¶

设 G 是 K 上维数 n 的紧李群.~假设李代数 L(G) 是单的. 对所有 $g \in G$, 每个整数 $m \geqslant 1$ 以及 G 中 e 的每个邻域 V, 令 M(g, m, V) 表示 G 中形如 $\prod_{i=1} x_i(y_i, g) x_i^{-1}$ 的元素的集合, 其中 $x_1, \ldots, x_m, y_1, \ldots, y_m$ 属于 V.

**(a)** 证明若 g 是中心化子不开的 G 中元素, m 是一个 $g$$G$$m$$\geqslant n$ 的整数且 V 是 e 的邻域, 则 M(g, m, V) 是 e 的邻域. (存在 $V$$e$$M(g, m, V)$$e$$a \in L(G)$, 使 $(\operatorname{Ad} g)(a) \neq a$. 令 $\phi$ 为 G 的一个指数映射. 令 y 为 0 处映射 $G$$y$$\lambda \mapsto \langle \phi(xa), g \rangle$ 的切映射对 1 的像 (其中 $\lambda \in K$). 则 $b = (\operatorname{Ad} g - 1)(a) \neq 0$. 存在 V 中的 $x_1, \ldots, x_m$, 使 $V$ 包含 L(G) 的一个基. 考虑映射$\{(\operatorname{Ad} x_1)(b), \ldots, (\operatorname{Ad} x_m)(b)\}$$L(G)$

$$
\left(x _ {1} ^ {\prime}, \dots , x _ {m} ^ {\prime}, y _ {1}, \dots , y _ {m}\right) \mapsto \prod_ {i = 1} ^ {n} x _ {i} ^ {\prime} (y _ {i}, g) x _ {i} ^ {\prime - 1}
$$

从 $\mathbf{G}^{2m}$ 到 G. 证明在 $(x_{1},\ldots ,x_{m},e,\ldots ,e)$ 处的切映射是满射.)

**(b)** 令 $\mathbf{U}$ 为 $e$$\mathbf{G}$ 中 e 的一个邻域. 令 m 为一个 $m$$\geqslant 1$ 的整数. 证明存在一个中心化子不开的 $g$$\mathbf{G}$ 中元素 g, 使得 $\mathbf{M}(g, m, \mathbf{G}) \subset \mathbf{U}$. (利用 $\mathbf{G}$ 的紧性作反证.)

**(c)** 设 $\mathbf{G}'$ 是其李代数为单的 K 上的紧李群. 若 $\mathbf{K}$$\phi: \mathbf{G} \to \mathbf{G}'$ 是抽象群的双射同态, 则 $\phi$ 连续. (对 $\mathbf{G}'$ 应用 (b), 对 $\mathbf{G}$ 应用 (a).)

## 解答

**(a)** 在本情形，元素中心化子开当且仅当其 $\operatorname{Ad}$ 为恒等：一向对共轭微分，另一向由指数自然性知它与一个单位邻域逐点交换。故题给 $g$ 可取 $a$ 使
$b=(\operatorname{Ad}(g^{-1})-1)a\ne0$，它是曲线 $(\exp(ta),g)$ 的切向量（若用反向交换子约定，相应换符号）。取开单位邻域 $V_0\subset V$。$b$ 在 $x\in V_0$ 的 $\operatorname{Ad}(x)$ 下的像所张成的空间是李理想：对每个这样的 $x$，左乘充分小的 $\exp(tX)$ 仍在 $V_0$，向 $t=0$ 微分即可；该张成有限维故闭。它非零，所以由单性为全 $\mathfrak g$。从中选 $n$ 个像作基，多出的 $x_i$ 可取单位。

在固定这些 $x_i$ 的映射 $(y_i)\mapsto\prod_{i=1}^m x_i(y_i,g)x_i^{-1}$ 中，单位点处对第 $i$ 个 $y$ 变量沿 $a$ 的导数为 $\operatorname{Ad}(x_i)b$。故切映射满射，次浸入定理保证其像含单位邻域，且可将 $y_i$ 限在 $V$ 中。这就证明了 $M(g,m,V)$ 的结论。

**(b)** 关于 $(g,(x_i,y_i))$ 的上述乘积连续，$g=1$ 时在所有参数上恒为 $1$。参数空间 $G^{2m}$ 紧，故由管状邻域性质，存在 $g$ 的单位邻域 $B$，使每个 $g\in B$ 对所有参数的值均在 $U$。$B$ 内存在 $\operatorname{Ad}(g)\ne1$ 的元，否则 $\operatorname{Ad}$ 在单位附近为恒等，微分给 $\operatorname{ad}=0$，与单李代数非交换矛盾。对此 $g$，中心化子不开且 $M(g,m,G)\subset U$。

**(c)** 在紧群中，中心化子开放等价于指数有限：开陪集覆盖紧群，故只有有限个；反向，因为中心化子闭，有限指数时补集为有限个闭陪集并。故这一性质由抽象群同构保持。取任意 $G'$ 的单位邻域 $U'$，取 $m\ge\dim G$，按 (b) 在 $G'$ 选 $g'$。其原像 $g$ 中心化子不开，按 (a) $M(g,m,V)$ 含单位邻域，而 $\phi$ 将其送入 $M(g',m,G')\subset U'$。于是 $\phi$ 在单位连续，从而处处连续。

---
