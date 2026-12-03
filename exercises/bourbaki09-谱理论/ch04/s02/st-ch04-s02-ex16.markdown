## 题面

除另有说明外，在本节的各习题中，E 表示一个复希尔伯特空间。

我们沿用上一个习题的记号，并假设 S 与 F 是有限的。我们用 $h_{G}$ 表示图 G 的切格常数，它定义为

$$
h _ {\mathrm{G}} = \inf _ {\varnothing \neq \mathrm{V} \subset \mathrm{S}} \frac {\operatorname{Card} (\mathrm{E} (\mathrm{V} , \mathrm{S} - \mathrm{V}))}{\inf (\operatorname{Card} (\mathrm{V}) , \operatorname{Card} (\mathrm{S} - \mathrm{V}))},
$$

其中 E(V, W) 表示 G 的一个端点在 V 中、另一个端点在 W 中的箭所成的集。

**a)** 我们有 $\varrho(\mathrm{M}_{\mathrm{G}})=1$ ，并且 $\lambda=1$ 是 $\mathrm{M}_{\mathrm{G}}$ 的重数为 1 的特征值。我们有 $-1\in\mathrm{Sp}(\mathrm{M}_{\mathrm{G}})$ 当且仅当 G 是二部的（参见 TA, II, p. 219 的习题 2）；这时，$\mathrm{M}_{\mathrm{G}}$ 的谱在 $\lambda\mapsto-\lambda$ 下不变，并且 $\lambda$ 的谱重数等于 $-\lambda$ 的谱重数对所有 $\lambda\in\mathbf{C}$ 成立。

我们用 $\mathrm{L}_{0}^{2}(\mathrm{S},\nu)$ 表示在 $\mathrm{L}_{\mathbf{C}}^{2}(\mathrm{S},\nu)$ 中、$M_{G}$ 的相应于特征值 1 与 -1 的诸特征空间之并的正交补。通过向子空间的过渡诱导的自同态 $M_{G}$ 是 $\mathrm{L}_{0}^{2}(\mathrm{S},\nu)$ 的自同态，记作 $M_{G,0}$。我们有 $\varrho(\mathrm{M}_{\mathrm{G},0}) < 1$。我们用 $\lambda_{1}(\mathrm{G})$ 表示 $1 - M_{G}$ 的最小非零特征值。

**b)** 设 $v_{+} = \sup v(x)$ ，$v_{-} = \inf v(x)$ 。我们有

$$
\lambda_ {1} (\mathrm{G}) \leqslant \frac {2 v _ {+}}{v _ {-} ^ {2}} h _ {\mathrm{G}}.
$$

**c)** 设 $\varphi\colon S\to\mathbf{R}$ 是 $S$ 上的非常数实值函数；令 $m=\inf\varphi(x)$ ，$M=\sup\varphi(x)$ 。设 $t_{0}\in\mathbf{R}$ 使得：对每个 $t\in\mathbf{R}$ ，集合 $W_{t}=\overline{\varphi}^{-1}(]-\infty,t_{0}[)$ 满足 $\mathrm{Card}(W_{t})\leqslant\mathrm{Card}(S)/2$ 当且仅当 $t<t_{0}$ 。设 $\nu$ 是支撑含于 $[m,M]$ 的无原子测度（INT, V, p. 67 的定义 5）。令

$$
\mathrm{A} = \frac {1}{2} \sum_ {(x, y) \in \mathrm{S} ^ {2}} a (x, y) \nu ([ \varphi (x), \varphi (y) ])
$$

$$
\mathrm{B} = \sum_ {x \in \mathrm{S}} \nu ([ t _ {0}, \varphi (x) ]),
$$

其中，当 $a < b$ 是实数时，我们记 $\nu([b, a]) = \nu([a, b])$ 。存在 $t \in \mathbf{R}$ 使得

$$
\frac {\operatorname{Card} \left(\mathrm{E} \left(\mathrm{W} _ {t} , \mathrm{S} - \mathrm{W} _ {t}\right) \right.}{\inf \left(\operatorname{Card} \left(\mathrm{W} _ {t}\right) , \operatorname{Card} \left(\mathrm{S} - \mathrm{W} _ {t}\right)\right)} \leqslant \frac {\mathrm{A}}{\mathrm{B}}.
$$

**d)** 我们有

$$
h _ {\mathrm{G}} \leqslant v _ {+} \sqrt {2 \lambda_ {1} (\mathrm{G})}.
$$

（把上一问题应用于 $\varphi$ 取为 $\mathrm{M_G}$ 的相应于特征值 $\lambda_1(\mathrm{G})$ 的特征函数并且 $\nu$ 取适当选取的测度的情形。）

**e)** 我们称一个族 $(\mathrm{G}_{j})_{j\in\mathrm{J}}$ （由有限图 $\mathrm{G}_{j}=(\mathrm{S}_{j},\mathrm{F}_{j},o_{j},t_{j},i_{j})$ 组成）为扩张图族，如果下列条件成立：

**(i)** 沿着 J 的有限子集的余集滤子，我们有 $\mathrm{Card}(\mathrm{S}_{j}) \to +\infty$ ；

**(ii)** 存在 $C \geqslant 0$ ，使得对每个 j 及每个 $x \in S_{j}$ ，$G_{j}$ 在 x 处的度 $\leqslant C$ ；

**(iii)** 存在 $\delta > 0$ ，使得 $h_{\mathrm{G}_j} \geqslant \delta$ 对所有 $j \in \mathrm{J}$ 成立。

证明 $(\mathrm{G}_{j})$ 是扩张图族当且仅当 (i)、(ii) 以及条件

(iii') 存在 $\delta > 0$ ，使得 $\lambda_1(G_j) \geqslant \delta$ 对所有 $j \in J$ 成立。

## 解答

a) 由前题的能量恒等式，常数给特征值 1，$1-M_G$ 的核由沿边相等的函数组成，连通时只有常数。特征值 $-1$ 等价于有非零函数沿每条边改变符号，连通性使其无零点，这恰确定二部划分。乘以二部符号函数是酉对合，与 $M_G$ 反交换，故谱和重数成对。删掉这些端点后，有限维谱半径严格小于 1。

b) 写 $m_V=\sum_{x\in V}v(x)$。对非平凡 $V$，用 $1_V$ 减去关于 $\mu$ 的平均作试验函数。其平方范数为 $m_V m_{S\setminus V}/(m_V+m_{S\setminus V})$，能量等于过割的边数（按有向两次计数时为其一半）。故 Rayleigh 商至多 $2h(V)/v_-$，其中 $h(V)$ 是该割的题给比值。对 $V$ 取下确界，并用 $v_+\ge v_-$，即得所给较弱上界。

c) 令 $W_t=\{x:\varphi(x)<t\}$，$t_0$ 取一个中位数，这样 $t<t_0$ 时 $W_t$ 至多半数，$t>t_0$ 时其补至多半数。题中集合的阈值应随 $t$ 变化；有并列值时无需严格的「当且仅当」。对非零的无原子 $\nu$，逐项积分得
$$
A=\int \operatorname{cut}(W_t)\,d\nu(t),\qquad
B=\int\min(|W_t|,|S\setminus W_t|)\,d\nu(t).
$$
第一式因边两端值夹住 $t$ 才穿过割，第二式对 $t<t_0$ 数 $W_t$，对 $t>t_0$ 数补，正是各区间 $[t_0,\varphi(x)]$ 的加总。端点无测度，$B>0$，故存在一个割，其比值不大于加权平均 $A/B$。这里 $\operatorname{cut}$ 采用前题能量中的边数；若用双向箭计数，应在两处同时采用同一约定。若允许零测度，题给 $A/B$ 无定义。

d) 取 $\varphi$ 为 $1-M_G$ 的 $\lambda_1$ 的实特征向量，$\mu$ 平均为零，减去基数中位数。将得到的函数分成正负两部分。平方范数之和至少是原 $\varphi$ 的平方范数（减常数使其更大），能量之和至多原能量（逐边比较），故一个非零部分 $g$ 的商不超过 $\lambda_1$。它非负并至多在半数点非零。对其平方作层集积分，
$$
h_G\sum_x g(x)^2\le \sum_{\{x,y\}\text{边}}|g(x)^2-g(y)^2|
\le \mathcal E(g)^{1/2}(2\|g\|_{L^2(\mu)}^2)^{1/2}.
$$
最后用 Cauchy–Schwarz 和 $\sum_{\text{边}}(g(x)+g(y))^2\le2\sum_xv(x)g(x)^2$。由 $\|g\|_{L^2(\mu)}^2\le v_+\sum g(x)^2$ 得所需结论。式中的过割计数与 c) 一致取每条边一次。

e) 连通非平凡图有 $v_-\ge1$，由统一度界和 b)、d)，$\lambda_1$ 与 $h_G$ 的一致正下界相互推出。

---
