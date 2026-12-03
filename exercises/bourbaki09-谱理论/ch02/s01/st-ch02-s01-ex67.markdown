## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个非零实数 t，我们记 $s(t) = t/|t|$，并置 $s(0) = 0$（符号函数）。

若 E 是一个拓扑向量空间，$(x_{h})_{h\in\mathbf{Z}}$ 是 E 的元素的一个族，我们称通项为 $x_{h}$ 的级数在 E 中对称收敛到 $x\in E$，如果序列 $(s_{n})_{n\geqslant1}$（由

$$
s _ {n} = \sum_ {- n \leqslant h \leqslant n} x _ {h}
$$

所定义）在 E 中收敛到 $x$。

局部紧拓扑空间 X 上的概率测度是总质量为 1 的正测度。我们用 $\mathcal{P}(\mathrm{X})$ 表示 X 上概率测度所成的集合。

除另有说明外，G 表示一个局部紧交换拓扑群。

设 $k \geqslant 2$ 与 $\ell > k$ 为自然数。对每个整数 $N \geqslant 1$，我们用 $r_{k,\ell}(N)$ 表示满足下式的族 $(n_1, \ldots, n_\ell) \in \mathbf{N}^\ell$ 的个数

$$
n _ {1} ^ {k} + \dots + n _ {\ell} ^ {k} = \mathrm{N}.
$$

本练习的目标是证明：若 $\ell$ 相对于 $k$ 足够大，则 $r_{k,\ell}(\mathrm{N}) \geqslant 1$（“Waring 问题”）对每个 $\mathrm{N} \geqslant 1$ 成立。

我们用 $e\colon\mathbf{T}\to\mathbf{C}^{*}$ 表示由特征标 $x\mapsto e^{2i\pi x}$（$\mathbf{R}$ 的特征标）过渡到商而定义的特征标。

设 P ≥ 1 为整数。我们用 S $_{P}$ 表示 T 上满足下式的函数

$$
\mathrm{S} _ {\mathrm{P}} (x) = \sum_ {n = 1} ^ {\mathrm{P}} e (x n ^ {k}).
$$

我们用 $dx$ 表示 $\mathbf{T}$ 上的规范化 Haar 测度。

**a)** 若 $\mathrm{P} > \mathrm{N}^{1 / k}$，则我们有

$$
r _ {k, \ell} (\mathrm{N}) = \int_ {\mathbf {T}} \mathrm{S} _ {\mathrm{P}} (x) ^ {\ell} e (- \mathrm{N} x) d x.
$$

**b)** 设 $\delta$ 为满足 $0 < \delta < 1/3$ 的实数，并设 $\mathrm{P} = [\mathrm{N}^{1/k}]$。我们假设 N 充分大，使得 $\mathrm{P} \geqslant 1$。设 $a$ 与 $q$ 为满足 $1 \leqslant q \leqslant \mathrm{P}^{\delta}$ 的互素整数。我们用 $\mathrm{M}_{a,q}$ 表示开区间在 $\mathbf{T}$ 中的像

$$
\left. \right] \frac {a}{q} - \frac {1}{\mathrm{P} ^ {k - \delta}}, \frac {a}{q} + \frac {1}{\mathrm{P} ^ {k - \delta}} \Big [.
$$

对 $x\in \mathrm{M}_{a,q}$，有

$$
\sum_ {n = 1} ^ {\mathrm{P}} e ^ {2 i \pi x n ^ {k}} = \frac {1}{q} \mathrm{S} (a; q) \mathrm{I} \Bigl (x - \frac {a}{q} \Bigr) + \mathrm{O} (\mathrm{P} ^ {2 \delta})
$$

（当 N → +∞），其中

$$
\mathrm{S} (a; q) = \sum_ {x = 1} ^ {q} e \left(\frac {a x ^ {k}}{q}\right), \quad \mathrm{I} (y) = \int_ {0} ^ {\mathrm{P}} e \left(y t ^ {k}\right) d t.
$$

**c)** 我们用 M 表示诸集合 $M_{a,q}$ 的并，其中 q 取遍满足 $1 \leqslant q \leqslant P^{\delta}$ 的整数，a 取遍与 q 互素且满足 $1 \leqslant a < q$ 的整数。若 $\delta < 1/5$，则存在实数 $\delta' > 0$ 使得

$$
\int_ {\mathrm{M}} \mathrm{S} _ {\mathrm{P}} (x) ^ {\ell} e (- \mathrm{N} x) d x = \mathrm{P} ^ {\ell - k} \mathfrak {S} (\mathrm{P} ^ {\delta}, \mathrm{N}) \mathrm{J} (\mathrm{P} ^ {\delta}) + \mathrm{O} (\mathrm{P} ^ {\ell - k - \delta^ {\prime}})
$$

（当 N → +∞），其中我们对 Q ≥ 1 置

$$
\mathfrak{S}(\mathrm{Q},\mathrm{N}) = \sum_{1\leqslant q\leqslant \mathrm{Q}}\sum_{\substack{a = 1\\ (a,q) = 1}}^{q}\Big(\frac{1}{q}\mathrm{S}(a;q)\Big)^{\ell}e\Big(-\frac{aN}{q}\Big)
$$

$$
\mathrm{J(Q)} = \int_ {- \mathrm{Q}} ^ {\mathrm{Q}} \Bigl (\int_ {0} ^ {1} e (y t ^ {k}) d t \Bigr) ^ {\ell} e (- y) d y.
$$

**d)** 我们有

$$
\mathrm{J} (\mathrm{Q}) = \frac {\Gamma (1 + 1 / k) ^ {\ell}}{\Gamma (\ell / k)} + \mathrm{O} (\mathrm{Q} ^ {- (\ell / k - 1)})
$$

（当 Q → +∞）。（首先证明

$$
\mathrm{J} (\mathrm{Q}) = \frac {1}{k ^ {\ell}} \int_ {\mathrm{X} _ {\ell}} (y _ {1} \dots y _ {\ell - 1} (1 - y _ {1} - \dots - y _ {\ell - 1})) ^ {- 1 + 1 / k} d y + \mathrm{O} (\mathrm{Q} ^ {- (\ell / k - 1)})
$$

其中

$$
\mathrm{X} _ {\ell} = \left\{\left(y _ {1}, \dots , y _ {\ell - 1}\right) \in \left(\mathbf {R} _ {+} ^ {*}\right) ^ {\ell - 1} \mid y _ {1} + \dots + y _ {\ell - 1} <   1 \right\},
$$

然后计算这个积分；参看 FVR VII，第 8 页，命题 4。）

**e)** 设 $\ell >\delta^{-1}k2^{k}$。存在 $\delta^{\prime} > 0$ 使得

$$
\int_ {\mathbf {T - M}} | \mathrm{S} _ {\mathrm{P}} (x) | ^ {\ell} e (- \mathrm{N} x) d x = \mathrm{O} (\mathrm{P} ^ {\ell - k - \delta^ {\prime}})
$$

（当 $N \rightarrow +\infty$）。（若 N 充分大且 $x \in R$ 的像位于 T-M 中，则存在互素的整数 a 与 q，使得

$$
\mathrm{P} ^ {\delta} \leqslant q \leqslant \mathrm{P} ^ {k - \delta}, \quad \left| x - \frac {a}{q} \right| \leqslant \frac {1}{q ^ {2}}.
$$

然后利用练习 66。）

**f)** 对每个素数 p 以及每个整数 $m \geqslant 1$，置

$$
\mathrm{A}(p^{m}) = \sum_{\substack{a = 1\\ (a,q) = 1}}^{p^{m}}\Big(\frac{1}{p^{m}}\mathrm{S}(a;p^{m})\Big)^{\ell}e\Big(-\frac{a\mathrm{N}}{p^{m}}\Big)
$$

以及

$$
\mathrm{N} (p ^ {m}) = \operatorname{Card} \left(\left\{\left(x _ {1}, \dots , x _ {\ell}\right) \in (\mathbf {Z} / p ^ {m} \mathbf {Z}) ^ {\ell} \mid x _ {1} ^ {k} + \dots + x _ {\ell} ^ {k} = \mathrm{N mod.} p ^ {m} \right\}\right).
$$

当 $\ell > 2^k$ 时，有

$$
1 + \sum_ {m = 1} ^ {+ \infty} \mathrm{A} (p ^ {m}) = \lim _ {m \to + \infty} \frac {\mathrm{N} (p ^ {m})}{p ^ {m (\ell - 1)}}.
$$

**g)** 当 $\ell > 2^k$ 时，有 $\mathfrak{S}(\mathrm{Q}, \mathrm{N}) = \mathfrak{S}(\mathrm{N}) + o(1)$（当 $\mathrm{Q} \to +\infty$），其中

$$
\mathfrak {S} (\mathrm{N}) = \prod_ {p} \Bigl (1 + \sum_ {m \geqslant 1} \mathrm{A} (p ^ {m}) \Bigr),
$$

该乘积取遍所有素数，且是绝对收敛的。

**h)** 设 p 为素数。设 $\nu \geqslant 0$ 为使得 $k = p^{\nu}r$（其中 p 不整除 r）成立的整数。我们用 $\gamma$ 表示整数

$$
\gamma = \left\{ \begin{array}{l l} \nu + 1 & \text { if } p \geqslant 3 \\ \nu + 2 & \text { otherwise. } \end{array} \right.
$$

若存在整数 $(n_1, \ldots, n_\ell)$ 使得 $p$ 不整除所有的 $n_i$，并且使得

$$
x _ {1} ^ {k} + \dots + x _ {\ell} ^ {k} \equiv 0 \mathrm{mod.} p ^ {\gamma},
$$

则

$$
\lim _ {m \to + \infty} \frac {\mathrm{N} (p ^ {m})}{p ^ {m (\ell - 1)}} > 0.
$$

**i)** 存在 $\ell > k$ 使得：若 N 充分大，则 $\mathfrak{S}(N) > 0$。（利用上一小问以及练习 33 的 h)。）

**j)** 存在整数 $\ell > k$ 使得 $r_{k,\ell}(\mathrm{N}) \geqslant 1$ 对每个整数 $\mathrm{N} \geqslant 1$ 成立。

## 解答

记 $e(t)=e^{2\pi it}$、$D=2^{k-1}$。以下计数时区分允许零和只允许严格正整数的表示。

**a)** 将 $S_P(x)^\ell$ 展开并用 $\int_{\mathbf T}e(mx)\,dx=1_{m=0}$，题面右端计数的是 $n_i\in[1,P]\cap\mathbf Z$ 的表示。若 $P\ge\lfloor N^{1/k}\rfloor$，所有严格正的表示都满足这一上界。允许 $n_i=0$ 的 $r_{k,\ell}(N)$ 则应把积分中的 $S_P$ 换成 $1+S_P$。原等式例如在 $N=1$ 时左端为 $\ell$ 而右端为 $0$。以下证明充分大的 $N$ 甚至有严格正的表示。

**b)** 写 $x=a/q+\beta$。对每个剩余类 $j\bmod q$，其在 $(0,t]$ 中的计数与 $t/q$ 之差绝对值至多 $1$。对 $t\mapsto e(\beta t^k)$ 作 Stieltjes 分部积分，得
$$
\sum_{\substack{1\le n\le P\\n\equiv j\bmod q}}e(\beta n^k)
=\frac1q I(\beta)+O(1+|\beta|P^k).
$$
乘以 $e(aj^k/q)$ 并求和，误差为 $O(q(1+|\beta|P^k))=O(P^{2\delta})$，一致于主弧。

**c)** 主弧须包括 $q=1$ 时的 $0/1$，亦即在题面所用枚举中取 $1\le a\le q$、$(a,q)=1$；否则下式左端少了 $0$ 弧。记 $Q=P^\delta$。不同既约分数的圆周距离至少 $Q^{-2}$，而弧宽 $2P^{-k+\delta}$ 小于此值（当 $P$ 充分大），故各弧不交。它们的总长 $O(P^{-k+3\delta})$。把 b) 的近似升到 $\ell$ 次幂，因各主项和原和都由 $P$ 控制，点态误差为 $O(P^{\ell-1+2\delta})$，积掉总长得 $O(P^{\ell-k-1+5\delta})$。

在主项积分中置 $y=P^k\beta$，并记 $V(y)=\int_0^1 e(yt^k)\,dt$，得到
$$
P^{\ell-k}\mathfrak S(Q,N)\int_{-Q}^Q V(y)^\ell e(-Ny/P^k)\,dy .
$$
由 $N/P^k=1+O_k(P^{-1})$、$|V|\le1$，将指数换为 $e(-y)$ 的积分误差是 $O_k(P^{-1}Q^2)$。用平凡估计 $|\mathfrak S(Q,N)|\le O(Q^2)$，另得 $O(P^{\ell-k-1+4\delta})$。因此题面结论对校正后的主弧成立，可取 $\delta'=1-5\delta>0$。若去掉 $0$ 弧，$\mathfrak S(Q,N)$ 也须去掉 $q=1$ 的项 $1$；由 d) 这会改变主阶。

**d)** 置 $t^k=u$。$V$ 是 $w(u)=k^{-1}u^{1/k-1}1_{(0,1)}(u)$ 取正指数的 Fourier 变换。由 $u=s/|y|$ 换元，再对 $s\ge1$ 分部积分，$\int_0^R s^{1/k-1}e(\pm s)\,ds$ 一致有界，故 $|V(y)|\ll_k(1+|y|)^{-1/k}$。$\ell>k$ 使 $V^\ell$ 可积，因此全轴的积分是 $w^{*\ell}$ 的连续代表在 $1$ 的值，截断尾项为 $O(Q^{1-\ell/k})$。对 $0<t<1$，卷积积分中所有坐标 $\le t$，没有上截断。置 $y_i=t v_i$，得到
$$
w^{*\ell}(t)=k^{-\ell} t^{\ell/k-1}
\int_{\substack{v_i>0\\v_1+\cdots+v_{\ell-1}<1}}
 \left(v_1\cdots v_{\ell-1}(1-\textstyle\sum_{i<\ell}v_i)\right)^{1/k-1}\,dv .
$$
令 $t\uparrow1$；该单纯形积分可反复应用 Beta 积分，等于 $\Gamma(1/k)^\ell/\Gamma(\ell/k)$。用 $\Gamma(1+1/k)=\Gamma(1/k)/k$ 得题式。

**e)** 令 $R=\lfloor P^{k-\delta}\rfloor$。在圆上考察 $0,x,\ldots,Rx$；一个相邻间隙至多 $1/(R+1)$，故有既约 $a/q$、$1\le q\le R$ 使 $|x-a/q|\le1/(q(R+1))$，可通过更换代表元选取相应整分子。此误差小于 $P^{-k+\delta}$ 且不超过 $q^{-2}$。若 $x$ 不在校正后的主弧，就有 $q> P^\delta$。由习题 66 b)，
$$
|S_P(x)|\ll_{\varepsilon,k}P^{1-\delta/D+\varepsilon}.
$$
如 $\ell>\delta^{-1}k2^k$，可取 $\varepsilon=\delta/(2D)$，得整个次弧上 $\int|S_P|^\ell\ll P^{\ell-k-\delta'}$，其中 $\delta'=\ell\delta/(2D)-k>0$。这也控制带相位的题面积分和 a) 所需的次弧贡献。

**f)** 对任意 $q$ 定义 $A(q)$ 为 $\mathfrak S(Q,N)$ 中分母为 $q$ 的部分，并置 $A(1)=1$。模 $p^m$ 的加法特征标正交性给出
$$
\frac{N(p^m)}{p^{m(\ell-1)}}=
\sum_{a\bmod p^m}
  \left(p^{-m}\sum_{x\bmod p^m}e(a x^k/p^m)\right)^\ell e(-aN/p^m)
=\sum_{j=0}^m A(p^j).
$$
第二式将 $a/p^m$ 化为既约分数，然后将 $x$ 化到该分母下。习题 66 b) 取长度 $q$、首项系数 $a/q$，得 $|q^{-1}S(a;q)|\ll_{\varepsilon,k}q^{-1/D+\varepsilon}$。若 $\ell>2^k=2D$，取 $\varepsilon$ 使 $\sigma=\ell(1/D-\varepsilon)>2$，则 $|A(q)|\ll_{\varepsilon,k,\ell}q^{1-\sigma}$，故所需极限和级数都存在。

**g)** 若 $(q_1,q_2)=1$，模 $q_1q_2$ 的每个原始加法特征标唯一分解为两个原始加法特征标的乘积。即既约相位可唯一写成 $a/(q_1q_2)=a_1/q_1+a_2/q_2\bmod1$。中国剩余定理使归一化幂和及 $e(-aN/(q_1q_2))$ 各自分解，于是 $A(q_1q_2)=A(q_1)A(q_2)$。f) 的绝对估计在 $N$ 上一致，所以
$$
\mathfrak S(Q,N)=\prod_p\left(1+\sum_{m\ge1}A(p^m)\right)+O(Q^{2-\sigma}).
$$
有限素数积先展开，再由 $\sum_q|A(q)|<\infty$ 取极限，证明了绝对收敛和等式。

**h)** 题面同余式右端须为 $N$。字面取 $k=9,p=3,\ell=10,N=11$ 时，$\gamma=3$，模 $27$ 的九次幂只有 $0$ 和 $\pm1$：对单位写 $u=\pm1+3t$，二项式展开得 $u^9\equiv\pm1\bmod27$；非单位的九次幂为 $0$。$1^9+(-1)^9$ 给出原假设的原始零表示，但十个 $0,\pm1$ 的和不可能为 $11\bmod27$，所以 $N(3^m)=0$（$m\ge3$）。

证明校正后的断言。设 $x_1$ 是一个单位坐标、$k=p^\nu r$ 且 $p\nmid r$。若 $m\ge\gamma$，则
$$
(x_1+t p^{m-\nu})^k\equiv x_1^k+t p^m r x_1^{k-1}\pmod{p^{m+1}}.
$$
事实上 $v_p(\binom{k}{j})\ge\nu-v_p(j)$，来自 $j\binom{k}{j}=k\binom{k-1}{j-1}$。对 $j\ge2$，$(j-1)(m-\nu)-v_p(j)\ge1$，在 $p$ 奇时用 $m-\nu\ge1$，在 $p=2$ 时用 $m-\nu\ge2$。因线性系数为单位，$t\bmod p$ 唯一决定下一位。固定其余坐标模 $p^\gamma$，任意取其模 $p^m$ 的提升，再从初值逐位抬升 $x_1$，至少得到 $p^{(m-\gamma)(\ell-1)}$ 个解。故归一化计数的下界为 $p^{-\gamma(\ell-1)}$。

也可直接确认该极限在初设的每个 $\ell>k$ 下存在。把至少有一个单位坐标的解，按首个单位坐标、该坐标模 $p^{\gamma-\nu}$ 的值以及其他坐标模 $p^\gamma$ 的值分组。由上述公式（取 $m=\gamma$）知是否解同余式模 $p^\gamma$ 在各组内恒定；每个可行组内，对其余坐标每种提升，首个单位坐标在模 $p^{m-\nu}$ 的选法唯一，模 $p^m$ 则有 $p^\nu$ 种。因此原始部分的归一化计数从 $m=\gamma$ 起恒定。若所有坐标都被 $p$ 整除，此部分在 $m\ge k$ 时只可能在 $p^k\mid N$ 的情形出现；换元 $x_i=p y_i$，其归一化计数是右端 $N/p^k$ 的模 $p^{m-k}$ 归一化计数乘 $p^{k-\ell}$。因 $N\ge1$，这一步递归有限。于是极限存在，且在校正后的假设下严格正。

**i)** 对奇素数 $p\nmid k$，令 $d_0=(k,p-1)$，则模 $p$ 的 $k$ 次幂集合 $B$（含 $0$）有 $1+(p-1)/d_0$ 个元素。Cauchy–Davenport 不等式反复应用表明 $d_0 B=\mathbf F_p$，其中 $d_0 B$ 表示 $d_0$ 重和集。简证该不等式：若两个非空集合 $U,V$ 的大小分别为 $u,v$ 且 $u+v\le p+1$，假设 $U+V$ 可装入 $u+v-2$ 个元素的集合 $C$。多项式 $\prod_{c\in C}(X+Y-c)$ 消失于 $U\times V$，故其 $X^{u-1}Y^{v-1}$ 系数为零（分别对两个变量作 Lagrange 插值求和，次数低于目标者均消失）。但该系数是 $\binom{u+v-2}{u-1}\ne0$ 于 $\mathbf F_p$。若 $u+v>p+1$，则每个 $t-V$ 都与 $U$ 相交。由此可把 $N-1$ 表成至多 $d_0\le k$ 个 $k$ 次幂，再加入一个 $1$，得到 h) 所需的单位坐标。对 $p=2$ 或 $p\mid k$ 的有限组素数，令 $\ell$ 至少为其中最大的 $p^\gamma$，即可取 $N\bmod p^\gamma$ 个 $1$（余数为零取 $p^\gamma$ 个），再用零填充。其他素数的表示也可填充为 $\ell$ 项。

选 $\ell$ 同时满足 e) 及 f) 的界。由 h) 各局部因子在每个 $N$ 上严格正，并有对固定 $p$ 独立于 $N$ 的正下界。又由 f)，每个因子与 $1$ 的距离至多 $C p^{1-\sigma}$（$\sigma>2$），对所有充分大的 $p$ 有一致的因子下界 $1-C p^{1-\sigma}>0$，这些下界的乘积为正。连同有限个小素数，得到 $\mathfrak S(N)\ge c_{k,\ell}>0$，对所有 $N\ge1$ 一致。

**j)** 取任一 $0<\delta<1/5$ 和 i) 中足够大的 $\ell$。由 a)、c)、d)、e)、g)，严格正的表示数满足
$$
r_{k,\ell}^{+}(N)
=P^{\ell-k}\left(\mathfrak S(N)\frac{\Gamma(1+1/k)^\ell}{\Gamma(\ell/k)}+o(1)\right).
$$
误差对 $N$ 一致，故由 i) 知它对每个充分大的 $N$ 为正。设余下只需覆盖 $N\le N_0$，取 $L\ge\max(\ell,N_0)$。大 $N$ 的表示加零补足至 $L$ 项，小 $N$ 则用 $N$ 个 $1$ 再加零，得到所有 $N\ge1$ 的结论。

---
