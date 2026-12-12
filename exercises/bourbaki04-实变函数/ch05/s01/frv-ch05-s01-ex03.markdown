## 题面

a) 设 $(\alpha_{i},\beta_{i})$ 是 $n$ 个互异的实数对（由实数 $\geqslant 0$ 组成），异于 $(0,0)$ ，且满足 $\inf_{i}\alpha_{i} = \inf_{i}\beta_{i} = 0$ 。考察方程

$$
f (x, y) = \sum_ {i = 1} ^ {n} a _ {i} x ^ {\alpha_ {i}} y ^ {\beta_ {i}} \left(1 + \varphi_ {i} (x, y)\right) = 0
$$

其中诸 $a_{i}$ 是 $\neq0$ 的实数，诸 $\varphi_{i}$ 是正方形 $0\leqslant x\leqslant a,0\leqslant y\leqslant a$ 上的连续函数，且当 $(x,y)$ 趋于 $(0,0)$ 时趋于 0。假设存在一个函数 g，它在区间 [0,b] 上为正且连续，随 x 趋于 0，且满足 $f(x,g(x))=0$ （对所有 $x\in[0,b]$ ）。证明：对每个实数 $\mu>0$ ，当 x 趋于 0 时 $g(x)/x^{\mu}$ 趋于一个有限或无穷的极限（利用 V, p.~217, prop. 9，对每个数 $t\geqslant0$ 考察方程 $f(x,tx^{\mu})=0$ ）。

b) 为使 $g(x)/x^{\mu}$ 趋于一个有限极限 $\neq0$ ，必须 $\mu$ 满足：至少存在两个互异的对 $(\alpha_{h},\beta_{h})$ 与 $(\alpha_{k},\beta_{k})$ ，使 $\alpha_{h}+\mu\beta_{h}=\alpha_{k}+\mu\beta_{k}$ ，且对每个其余的对 $(\alpha_{i},\beta_{i})$ 有 $\alpha_{i}+\mu\beta_{i}\geqslant\alpha_{h}+\mu\beta_{h}$ 。这样就得到有限多个可能的值 $\mu_{j}(1\leqslant j\leqslant r)$ ；数 $-1/\mu_{j}$ 是平面 $R^{2}$ 中这样的仿射直线的斜率：这些直线至少包含点集 $(\alpha_{i},\beta_{i})$ 中的两个点，且该点集的其余各点都位于所考虑的直线上方（“牛顿多边形”）。

c) 设 $\mu_{1}$ 是诸数 $\mu_{j}$ 中最小者。证明 $g(x) / x^{\mu_1}$ 趋于一个有限极限（可能为零）。（首先证明总可假定：若 $i$ 与 $j$ 是两个互异的指标，则不能同时有 $\alpha_{i} \leqslant \alpha_{j}$ 与 $\beta_{i} \leqslant \beta_{j}$ ；由此推出可设 $\alpha_{1} = 0$ ， $\alpha_{i} > 0$ 与 $\beta_{i} < \beta_{1}$ （对 $i \neq 1$ ）；然后令 $g(x) = t(x)x^{\mu_1}$ ，证明 $t(x)$ 不能趋于 $+\infty$ （当 $x$ 趋于 0）。）

$d)$ 由 $c$ ) 出发，对 $r$ 作递归，推出存在一个指标 $j$ ，使 $g(x) / x^{\mu_j}$ 趋于一个有限极限 $\neq 0$ （当 $x$ 趋于 0）。

## 解答

**a)** 固定 $\mu>0$，记 $d=\min_i(\alpha_i+\mu\beta_i)$。对每个固定 $t>0$，
$$
x^{-d}f(x,tx^\mu)\longrightarrow P_\mu(t)
=\sum_{\alpha_i+\mu\beta_i=d}a_it^{\beta_i}.
$$
此和里指数互异。设 $t=e^s$，由 Rolle 定理归纳，具有 $k$ 个不同实指数的非零指数和在实轴至多有 $k-1$ 个不同零点：除去指数最小的指数因子再求导即少一项。因此若连续的 $g(x)/x^\mu$ 有不同的下、上极限，取其间的正 $t$ 且 $P_\mu(t)\ne0$。由介值定理，在任意小的正 $x$ 处都可有 $g(x)=tx^\mu$，与上式矛盾。

**b)** 若比值趋于 $t\in(0,\infty)$，沿 $y=g(x)$ 作同一归一化可得 $P_\mu(t)=0$，所以最小权重不能只有一项。每对不同点给出至多一个正 $\mu$，且直线 $\alpha+\mu\beta=d$ 的斜率为 $-1/\mu$，其余点在直线之上。

**c)** 将每个被另一项按两个坐标支配的单项式并入一个支配它的极小项的 $1+\varphi_i$ 中。差指数非负且至少一项正，其商连续并趋零。留下的点构成反链，可编号使 $\alpha_1=0$、$\alpha_i>0$ 且 $\beta_i<\beta_1$（$i>1$）。第一个下边是从 $(0,\beta_1)$ 出发的边，故 $\alpha_i+\mu_1(\beta_i-\beta_1)\ge0$。若 $g(x)=t(x)x^{\mu_1}$ 且 $t(x)\to\infty$，其余单项式对第一个的比值
$$
x^{\alpha_i+\mu_1(\beta_i-\beta_1)}t(x)^{\beta_i-\beta_1}
$$
均趋零，不能相消。由 a) 可知所求极限有限。

**d)** 令 $\nu(x)=\log g(x)/\log x$。若 $\nu$ 的下、上极限不同，取严格居间的正 $\mu$，则 $x^{\nu(x)-\mu}$ 有趋零和趋于无穷的子列，违背 a)。因此 $\nu$ 有扩充实数极限。极限为零时，$\alpha$ 最小项单独占优；极限为 $+\infty$ 时，$\beta$ 最小项单独占优。二者都不可能，故 $\nu\to\mu_*\in(0,\infty)$。在这个权重下，非最小权重项相对于任一最小权重项都趋零，因为其指数差趋于正数。最小权重项因而至少有两项。令 $t=g/x^{\mu_*}$；若 $t\to0$，最小权重项中 $\beta$ 最小者单独占优；若 $t\to\infty$，则 $\beta$ 最大者单独占优。由 a) 排除这两种极限，所得有限正极限即对应 b) 的某个 $\mu_j$。

---
