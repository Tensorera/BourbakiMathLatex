## 题面

设 E 是 Hausdorff 局部凸空间，X 是 E 中的紧凸集，P 是在 X 上连续且凸的有限数值函数所成的集；$\mu \prec \nu$ 表示由 P 在 $\mathcal{M}_{+}(X)$ 上定义的预序关系（习题 2）。

**a)** 试证 $\mu \prec \nu$ 是 $\mathcal{M}_{+}(\mathrm{X})$ 上的一个序关系（利用 TVS, II, §5 习题 29），并且，对每个 $x \in \mathrm{X}$ ，关系 $\varepsilon_x \prec \mu$ 等价于说 $\mu$ 的质量为 1 且 $x$ 是 $\mu$ 的重心。于是，对每个质量为 1 的（关于前述序关系的）极大测度 $\mu$ ，存在一个且仅一个 $x \in \mathrm{X}$ 使 $\varepsilon_x \prec \mu$ 。反之，每个 $z \in \mathrm{X}$ 都是至少一个极大测度的重心。为使 $x \in \mathrm{X}$ 是 $\mathrm{X}$ 的极值点，必须且只须 $\varepsilon_x$ 是极大测度。

**b)** 设 $\mu$ 是 $\mathrm{X}$ 上的极大测度，$f$ 是 $\mathcal{C}_{+}(\mathrm{X})$ 中的函数。试证：对每个 $\varepsilon > 0$ ，存在函数 $g$ 在 $\mathrm{X}$ 上连续且凸，使 $0 \leqslant g \leqslant f$ 且 $\mu(g) \geqslant \mu(f) - \varepsilon$ （利用习题 3 b) 与 2 d)）。由此推出 $\mu$ 的支集含于 $\mathrm{X}$ 的极值点所成之集的闭包中。

**c)** 设 $\mu$ 是 $X$ 上的极大测度，$(f_n)_{n \geqslant 1}$ 是 $\mathcal{C}_+(X)$ 中函数的递减序列。试证：若对每个极值点 $x \in X$ 序列 $(f_n(x))$ 趋于 0，则 $\lim_{n \to \infty} \mu(f_n) = 0$ （利用 $b$ ) 构造连续凸函数的递减序列 $(g_n)$ ，使 $0 \leqslant g_n \leqslant f_n$ 与 $\mu(g_n) \geqslant \mu(f_n) - \varepsilon$ 对一切 $n$ 成立，并证明序列 $(g_n(y))$ 对每个 $y \in X$ 趋于 0）。

**d)** 由 c) 推出：若 $A \subset X$ 不含任何极值点，且是 X 的紧子集序列 $(\mathrm{K}_{n})$ 之并，其中每个紧子集都是 X 中开集的可数交，则 $\mu(\mathrm{A}) = 0$ 对每个极大测度 $\mu$ 成立。

**e)** 设 $\mathcal{A}$ 是 X 上的连续函数所成的向量空间，这些函数是 E 上连续仿射线性函数在 X 上的限制。关系 $\lambda \prec \mu$ 蕴含等式 $\lambda(h) = \mu(h)$ 对每个函数 $h \in \mathcal{A}$ 成立；对每个函数 $f \in \mathcal{C}(\mathrm{X};\mathbf{R})$ ，$\mathrm{S}(f)$ （函数 $h \in \mathcal{A}$ 中满足 $f \leqslant h$ 者的下包络）也是函数 $g \in -\mathcal{P}$ 中满足 $f \leqslant g$ 者的下包络。对每个 $x \in X$ ，关系 $\varepsilon_x \prec \mu$ 等价于 $h(x) = \langle h, \mu \rangle$ 对一切 $h \in \mathcal{A}$ 成立；X 的极值点与 $\mathcal{A}$ -极值点相同。若 $f \in \mathcal{P}$ ，则对每个 $x \in X$ ，

$$
\mathrm{S} (f) (x) = \sup _ {\varepsilon_ {x} \prec \mu} \int f (y) d \mu (y)\tag{*}
$$

（利用习题 2 b)）。若只假定 f 在 X 上凸且上半连续，则此公式不一定再成立（用习题 1 b) 的记号，考虑在 I 在 K 中的像上等于 1、而在其余处等于 0 的函数 f）。

**f)** 试证：当把右端限于以 x 为重心的离散测度 $\mu$ 时，公式 (*) 仍然成立。

## 解答

**a)** $\mathcal P$ 含常数及连续仿射函数，并对和与有限最大值封闭。它的线性张成 $\mathcal P-\mathcal P$ 是函数格，例如 $\max(u-v,w-z)=\max(u+z,w+v)-v-z$。由仿射函数分点和格型 Stone–Weierstrass 定理，此张成在 $C(X)$ 中稠密，故习题 2(c) 给出反对称性及每个正测度以上都有极大测度。关系 $\varepsilon_x\prec\mu$ 蕴含质量为一，且由仿射函数及其负函数的比较得重心为 $x$。反向是连续凸函数的 Jensen 不等式，可以将函数写成连续仿射下界的上包络而得。由重心唯一性及 Zorn 引理，得到所述极大测度与重心的存在结论。

非极值点是两个不同点的非平凡凸组合，其点质量严格低于相应的两点测度，所以不极大。反之，若表示 $x$ 的概率测度不是点质量，可取某个连续仿射函数在其支集上非恒定。沿其两个不同值之间分割测度，所得两部分的重心具有不同的该坐标，故将 $x$ 表为非平凡凸组合。因此极值点的点质量极大。

**b)** 对 $\mathcal P$ 可应用习题 2(d) 中已证的有限最大值封闭版本。若 $\mu$ 极大，$\mu(-S(-f))=\mu(f)$，其中 $-S(-f)$ 是所有连续凸下界 $g\le f$ 的点态上包络。取 $\max(0,g)$ 后，这些下界可设非负，并构成递增有向族。连续下界的积分上确界是包络积分，故可选所求 $g$。若 $x$ 在极值点闭包之外，取在该闭包上为零而在 $x$ 处为正的 $f\in C_+(X)$。每个所述凸下界在极值点上为零，在有限凸组合上不大于零，再由 Krein–Milman 定理及连续性得 $g=0$。故 $\mu(f)=0$，$x$ 不能属于支集。

**c)** 选 $g_1$ 如 b)，积分误差小于 $\varepsilon/2$。已选 $g_{n-1}$ 时，对 $\min(f_n,g_{n-1})$ 应用 b)，取 $g_n$，使相应积分误差小于 $2^{-n}\varepsilon$。因 $f_n\le f_{n-1}$，
$$
0\le f_n-\min(f_n,g_{n-1})
\le f_{n-1}-g_{n-1}.
$$
归纳得 $\mu(f_n-g_n)\le\varepsilon$，且 $g_n$ 递减。其极限 $g$ 凸且上半连续，并在极值点上等于零。上半连续凸函数在紧凸集上的最大值可在极值点取得：非空紧最值集具有性质，一条线段的内点在其中时两个端点也在其中；取具有此性质的最小非空紧子集，若有两个不同点，用分隔它们的连续仿射函数再取该子集上的最值集，矛盾。故有单点，且该点为凸集的极值点。由此 $g=0$。控制收敛给 $\limsup\mu(f_n)\le\varepsilon$，再令 $\varepsilon\to0$。

**d)** 对一个所给紧集 $K=\bigcap_n U_n$，取连续 $0\le v_n\le1$，在 $K$ 上为一，在 $X\setminus U_n$ 上为零。令 $f_n=\min_{i\le n}v_i$，则它在 $X\setminus K$ 逐点趋零，并在 $K$ 上为一。由 c) 得 $\mu(K)=0$，继而可数并也是零集。

**e)** 由于 $h,-h\in\mathcal P$ 对每个 $h\in\mathcal A$ 成立，比较迫使在 $\mathcal A$ 上等值。以 $\mathcal A$ 测试等价于质量一且重心为 $x$，故 $\mathcal A$-极值点与凸极值点相同。若 $g\ge f$ 为连续凹函数，在任意 $x$ 处把 $(x,g(x)+\varepsilon)$ 与 $g$ 的闭凸下图严格分离，可得 $h\in\mathcal A$ 使 $h\ge g$ 且 $h(x)<g(x)+\varepsilon$。分离泛函的末坐标系数为正，因为同一竖线中的 $(x,g(x))$ 属于下图。故仿射上界与连续凹上界给出同一下包络。习题 2(b) 的第一公式应用于 $-\mathcal P$ 和 $\varepsilon_x$，即给出 (*)。

对文末声称的上半连续例外，若右端仍取一切重心测度，实际上 (*) 依然成立。设 $f$ 有限、凸且上半连续；$f$ 有上界，且习题 1(a) 中的有界性用于 $M-f$ 给出下界。由 Radon 正则性，$\lambda\mapsto\lambda(f)$ 在概率测度紧集上为上半连续，因为它是连续上界积分的下确界。因此
$$
D=\{(b_\lambda,t):\lambda\text{ 为概率测度},\ -N\le t\le\lambda(f)\}
$$
是紧凸集，其中 $-N\le\inf f$。对任何 $s$ 严格大于 (*) 的右端，严格分离 $(x,s)$ 与 $D$，末坐标系数仍为正，由此得到 $h\in\mathcal A$，$h\ge f$ 且 $h(x)<s$。另一方向则由仿射上界积分直接给出。题举的指标函数实际反驳的是 f) 的离散版本对上半连续函数的推广：在习题 1(b) 的 $K$ 内，令 $f=\mathbf1_{j(I)}$，它上半连续且凸（所有 $j(x)$ 都是极值点）。以 Lebesgue 测度为重心，习题 1(b) 的 $\mu$ 给出积分 $1$；每个有此重心的离散概率测度却在 $j(I)$ 上质量零。否则它在某个 $j(x)$ 有原子，重心在 $x$ 便有正原子质量，与 Lebesgue 测度矛盾。

**f)** 若 $f$ 连续，给定重心为 $x$ 的概率测度 $\mu$ 及 $\varepsilon>0$，取由有限个相对凸邻域覆盖所得的 Borel 分割 $B_i$，使 $f$ 在各邻域闭包上的振幅至多 $\varepsilon$。令 $x_i$ 为 $\mu$ 在 $B_i$ 上归一化限制的重心（忽略零质量）。此点在相应邻域闭包内，且 $\sum_i\mu(B_i)x_i=x$。因此离散概率 $\sum_i\mu(B_i)\varepsilon_{x_i}$ 有相同重心，而且其 $f$ 积分与 $\mu(f)$ 相差至多 $\varepsilon$。取上确界即得所求。

---
