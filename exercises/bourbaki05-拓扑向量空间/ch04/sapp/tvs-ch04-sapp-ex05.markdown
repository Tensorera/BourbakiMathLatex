## 题面

\* 设 G 为离散群。

**a)** 证明 G 上可以定义均值（练习 4），当且仅当 $\ell_{\mathbf{R}}^{\infty}(\mathbf{G})$ 中由诸函数 $\gamma(s)x - x$ （其中 $s \in \mathbf{G}$ ，$x \in \ell_{\mathbf{R}}^{\infty}(\mathbf{G})$ ）生成的闭向量子空间 N 异于 $\ell_{\mathbf{R}}^{\infty}(\mathbf{G})$ （利用 Hahn-Banach 定理）。

**b)** 假设对每个 $\varepsilon > 0$ 以及元素的每个有限序列 $s_1, \ldots, s_k$ （$\mathbf{G}$ 中的），存在非空有限子集 $\mathbf{F}$ （$\mathbf{G}$ 的），使得

$$
\operatorname{Card} (\mathrm{F} \cap s _ {j} \mathrm{F}) \geqslant (1 - \varepsilon) \operatorname{Card} (\mathrm{F}) \quad \text { for } \quad 1 \leqslant j \leqslant k.
$$

证明 G 上可以定义均值（利用 $a$ ) 并证明 $1 \notin \mathbf{N}$ ）。

**c)** 假设 G 上可以定义均值。设 $\varepsilon > 0$ ，并设 $s_1, \ldots, s_k$ 为 G 的元素。证明

$$
x \geqslant 0
$$

$$
\ell_ {\mathbf {R}} ^ {1} (\mathbf {G})
$$

$$
\| x \| = 1
$$

$\sum_{j=1}^{k}\|\gamma(s_j)x - x\| \leqslant \varepsilon.$ （在空间 $E = (\ell_{\mathbf{R}}^1(G))^k$ 中，考虑集 $C$ （由点 $(\gamma(s_j)x - x)_{1\leqslant j\leqslant k}$ 组成的），其中 $x$ 取遍 $\ell_{\mathbf{R}}^{1}(\mathbf{G})$ 中满足 $x \geqslant 0$ 与 $\| x \| = 1$ 的所有向量。证明 0 属于凸集 $C$ 对拓扑 $\sigma(E, E')$ 的闭包；为此，利用 $a$ )，并注意 $E$ 的单位球在 $E''$ 的单位球中对 $\sigma(E'', E')$ 稠密。

$$
x \geqslant 0
$$

$$
\ell_ {\mathbf {R}} ^ {1} (\mathbf {G})
$$

$$
a > 0,
$$

$$
s \in \mathbf {G}
$$

$$
x _ {a}
$$

$$
x (s) \geqslant a (i. e. x _ {a} (s) = 1 \text {if} x (s) \geqslant a, x _ {a} (s) = 0 \text {if} x (s) <   a)
$$

每个 $s \in \mathbf{G}$ 有 $\int_{0}^{\infty} x_r(s) \, dr = x(s)$ ，且对两个元素 $x \geqslant 0$ 、 $y \geqslant 0$ （属于 $\ell_{\mathbf{R}}^{1}(\mathbf{G})$ ），

$$
\int_ {0} ^ {\infty} \left| x _ {r} (s) - y _ {r} (s) \right| d r = \left| x (s) - y (s) \right|.
$$

**e)** 证明若 G 上可以定义均值，则对每个 $\varepsilon > 0$ 以及 G 的元素的每个有限序列 $s_1, \ldots, s_k$ ，存在 G 的非空有限子集 F，使得

$$
\operatorname{Card} (\mathrm{F} \cap s _ {j} \mathrm{F}) \geqslant (1 - \varepsilon) \operatorname{Card} (\mathrm{F}) \quad \text { for } \quad 1 \leqslant j \leqslant k.
$$

（证明：选定 $x$ （如 $c$ ) 中那样）之后，存在 $a > 0$ 使 $\sum_{j=1}^{k} \| \gamma(s_j) x_a - x_a \| \leqslant \varepsilon$ ；利用 $d$ 。) *

## 解答

**a)** 若有均值，它消去 $N$ 且在 $1$ 取 $1$，故 $N$ 真。反过来，Hahn–Banach 给非零连续实线性型消去 $N$，因而左不变。将它视作有界的有限可加有符号测度（在指标集的全部子集上），取其总变差。总变差非零、正且随双射平移相容，所以同样左不变。除以总质量便给均值。

**b)** 对有限若干平移差，取标准化的有限集指标 $\mathbf1_F/|F|$ 作平均。每项平移差的平均模至多 $\|x\|_\infty|F\triangle sF|/|F|\le2\varepsilon\|x\|_\infty$。故任何有限线性组合都不能在一致范数下逼近常数 $1$（否则相应平均接近 $1$，而可以在有限组合固定后使 $\varepsilon$ 任意小）。因此 $1\notin N$，由 a) 即得。

**c)** 题意为存在非负 $\ell^1$ 单位向量 $x$ 使最后的不等式成立。若零不在题给差向量凸集的范数闭包，严格分离给一组 $f_j\in\ell^\infty(G)$，使 $\sum_j\langle \gamma(s_j)x-x,f_j\rangle\ge c>0$ 对所有非负概率向量成立。在点质量处测试表明相应的群上函数 $\sum_j(f_j(s_j t)-f_j(t))$ 处处至少 $c$。但其不变均值为零，矛盾。故可取所需 $x$，甚至可由截断选有限支撑者。闭凸集的范数与弱闭包相同，也得到题中提示的弱闭包结论。

**d)** $\int_0^\infty1_{\{r\le x(s)\}}dr=x(s)$，而两个这类区间的对称差长度是两端点的绝对差，故两式逐点成立。

**e)** 用 c) 选 $x$ 使差范数之和严格小于 $2\varepsilon$。由 d) 和 Tonelli，
$$
\int_0^\infty |F_r|\,dr=1,\qquad
\int_0^\infty\sum_j|s_jF_r\triangle F_r|\,dr<2\varepsilon,
\quad F_r=\{s:x(s)\ge r\}.
$$
故某个 $r>0$ 有 $F_r$ 非空且 $\sum_j|s_jF_r\triangle F_r|\le2\varepsilon|F_r|$。它有限，因为 $x\in\ell^1$。由 $|s_jF_r|=|F_r|$ 即得所求。提示若把层集的差和绝对限制为 $\varepsilon$，当 $\varepsilon<1$ 时会误要求精确不变；需要的是与 $|F_r|$ 相比的界。

---
