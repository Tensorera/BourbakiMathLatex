## 题面

设 X 是非空紧空间，P 是 X 上取值于 $[-\infty, +\infty]$ 的下半连续数值函数所成的集；假定 P 包含有限常数。称点 $x \in X$ 为 P-极值点，如果测度 $\varepsilon_{x}$ 关于预序关系 $\mu \prec \nu (*)$ 是极小的；P-极值点所成之集记作 $\mathrm{Ch}_{\mathcal{P}}(\mathrm{X})$ 。

**a)** 试证：若 $\mathcal{P}'$ 是线性组合 $\sum_{i} c_i h_i$ （$\mathcal{P}$ 中函数的）所成之集

（系数 $\geqslant 0$ ）所成之集，则 $\mathcal{P}$ -极值点与 $\mathcal{P}'$ -极值点相同。

**b)** 对点 $x \in X$ ，试证下列条件等价：

$\alpha)$ $x$ 是 $\mathcal{P}$ -极值点。

$\beta)$ 对每个函数 $f \in \mathcal{C}(\mathrm{X}; \mathbf{R})$ 及每个 $\varepsilon > 0$ ，存在 $h \in \mathcal{P}'$ 使 $f \leqslant h$ 且 $h(x) \leqslant f(x) + \varepsilon$ 。

$\gamma)$ 对 $x$ 的每个开邻域 U 及每个 $\varepsilon > 0$ ，存在函数 $h \geqslant 0$ 属于 $\mathcal{P}'$ ，使 $h(x) \leqslant \varepsilon$ 且 $h(y) \geqslant 1$ 对一切 $y \in X - U$ 成立。（利用习题 2 b。）

此外，试证 $\mathrm{Ch}_{\mathcal{P}}(\mathrm{X})$ 中使 $\mathcal{P}$ 至少有一个函数在 $\mathrm{X}$ 达到其下确界的点所成之集在 $\mathrm{Ch}_{\mathcal{P}}(\mathrm{X})$ 中稠密。

**c)** 称 X 的子集 F 为 P-稳定的，如果它是闭的，且关系 $\lambda \prec \mu$ 与 $\operatorname{Supp}(\mu) \subset F$ 蕴涵 $\operatorname{Supp}(\lambda) \subset F$ 。试证：若 $u \in P$ 且 $F'$ 是 F 中使 u 在 F 达到其下确界的点所成之集，则 $F'$ 是 P-稳定的。

**d)** 再假定 $\mathcal{P}$ 分隔 X 的点。试证：对每个函数 $h \in \mathcal{P}$ ，集 $S_h$ （X 中使 $h$ 在 X 达到其下确界的点所成者）与 $\mathrm{Ch}_{\mathcal{P}}(X)$ 相交。（考察一个极小 $\mathcal{P}$ -稳定子集（含于 $S_h$ 者），并用 $c$ ) 证明这样的子集化为一点。）

**e)** 在与 $d$ ) 相同的假设下，试证：为使 $\mathbf{F}$ （$\mathbf{X}$ 的闭子集）包含 $\mathrm{Ch}_{\mathcal{P}}(\mathbf{X})$ ，必须且只须对每个函数 $h \in \mathcal{P}'$ ，$\mathbf{F}$ 与 $\mathbf{S}_h$ （使 $h$ 在 $\mathbf{X}$ 中达到其下确界的点所成之集）相交（利用 $b$ )）。由此推出：为使 $a \in \mathbf{X}$ 属于 $\mathrm{Ch}_{\mathcal{P}}(\mathbf{X})$ 的闭包，必须且只须对每个开邻域 $\mathbf{U}$ （含 $a$ ）都存在 $h \in \mathcal{P}'$ 与 $b \in \mathbf{U}$ ，使 $h(b) < h(x)$ 对一切 $x \in \mathbf{X} - \mathbf{U}$ 成立（换言之，$\mathbf{S}_h \subset \mathbf{U}$ ）。

**f)** 在 $d$ ) 的假设下，称 X 的子集 A 为 $\mathcal{P}$ -边，如果对每个函数 $h \in \mathcal{P}'$ ，$\mathrm{S}_h$ 与 A 相交。取 X 为 $\mathbf{R}^2$ 中以 $(-1,0)$ 与 $(1,0)$ 为心、以 1 为半径的两圆之并，取 $\mathcal{P}$ 为 $\mathbf{R}^2$ 上仿射线性函数在 X 上的限制所成之集。试证 $\operatorname{Ch}_{\mathcal{P}}(\mathrm{X})$ 由 X 的点 $(\xi, \eta)$ （其中 $|\xi| \geqslant 1$ ）组成。若 $a$ 是 $\mathcal{P}$ -极值点 $(1,1)$ ，试证存在 $a$ 的一个邻域 U，使得没有函数 $h \in \mathcal{P}'$ 满足 $h \geqslant 0$ 、$h(a) = 0$ 且 $h(y) \geqslant 1$ 在 $\mathrm{X} - \mathrm{U}$ 上成立。若 A 与 $\mathrm{A}'$ 分别是 $\operatorname{Ch}_{\mathcal{P}}(\mathrm{X})$ 中点 $(1,1)$ 与 $(-1,1)$ 的余集，则 A 与 $\mathrm{A}'$ 都是 $\mathcal{P}$ -边，但 $\mathrm{A} \cap \mathrm{A}'$ 则不然；因而不存在最小的 $\mathcal{P}$ -边。

$g)$ 设 $\mathbf{Y}$ 是第二个紧空间，$\mathcal{Q}$ 是 $\mathbf{Y}$ 到 $[-\infty, +\infty]$ 中的下半连续映射所成之集，且包含有限常数。设 $\mathcal{H}$ 为形如 $h = f \otimes g$ （$f \in \mathcal{P}$ ，$g \in \mathcal{Q}$ ）的函数所成之集；试证 $\mathrm{Ch}_{\mathcal{H}}(\mathrm{X} \times \mathrm{Y}) = \mathrm{Ch}_{\mathcal{P}}(\mathrm{X}) \times \mathrm{Ch}_{\mathcal{Q}}(\mathrm{Y})$ 。

## 解答

依题引《集合论》的定义，预序中的极小性在这里是说 $\lambda\prec\varepsilon_x$ 蕴含 $\lambda=\varepsilon_x$。原书函数值域是 $]-\infty,+\infty]$。若允许 $-\infty$，一般正线性组合或积分可能无定义，以下按原书的值域理解。

**a)** 对每个 $h\in\mathcal P$，它下半连续且有有限下界。积分对非负系数线性可加（允许正无穷），故比较 $\mathcal P$ 中的函数与比较其有限非负组合等价。

**b)** 对 $\mu=\varepsilon_x$ 用习题 2(b) 的第一公式，其左方是 $\sup_{\lambda\prec\varepsilon_x}\lambda(f)$。若 $x$ 为极值点，此值为 $f(x)$，即得 $\beta$。反向，若有 $\beta$，则任意 $\lambda\prec\varepsilon_x$ 满足 $\lambda(f)\le f(x)$ 对连续 $f$ 成立，由同时取 $-f$ 得到 $\lambda=\varepsilon_x$。由 $\beta$ 推 $\gamma$ 时，取连续 $0\le f\le1$，在 $x$ 为零而在 $X\setminus U$ 为一，并应用 $\beta$。若有 $\gamma$，则对 $\lambda\prec\varepsilon_x$，有 $\lambda(X\setminus U)\le\lambda(h)\le h(x)\le\varepsilon$。对所有 $\varepsilon$、$U$ 使用正则性，得 $\lambda=\varepsilon_x$。题称的稠密性按字面直接成立，因为常数在每一点达到下确界。若补有 d) 的分隔条件，还可以在每个含极值点的开集 $U$ 中用 $\gamma$ 取 $h$ 使全部最小点都在 $U$，再用 d) 得 $U$ 内一个为该 $h$ 的最小点的极值点。

**c)** 设 $F$ 是 $\mathcal P$-稳定的，记 $m=\inf_F u$。若 $m=+\infty$ 则 $F'=F$，空集也直接稳定。否则 $F'=\{u\le m\}\cap F$ 闭。对支于 $F'$ 的 $\mu$ 及 $\lambda\prec\mu$，已知 $\lambda$ 支于 $F$ 且与 $\mu$ 等质量。由 $u\ge m$ 于 $F$，有 $\lambda(u)\ge m\lambda(1)=\mu(u)$；比较又给相反不等式，故 $\int_F(u-m)\,d\lambda=0$。由下半连续性，$F$ 中任何 $u>m$ 的点都有一个相对开邻域，其上 $u-m$ 有正下界，故不在支集中。于是 $F'$ 稳定。

**d)** 由 c)，$S_h$ 是非空紧稳定集。非空紧稳定集的下降链之交仍是这样的集，因此可取其中的极小成员 $F$。如果 $F$ 含不同的两点，有 $u\in\mathcal P$ 区分它们，$u$ 的最小点集就是 $F$ 的非空真紧稳定子集，矛盾。故 $F=\{x\}$，于是 $\lambda\prec\varepsilon_x$ 时只可能 $\lambda=\varepsilon_x$。

**e)** 包含全部极值点的闭集与每个 $S_h$ 相交，这是 d) 用于 $\mathcal P'$。反之，若遗漏极值点 $x$，用 $\gamma$ 取 $U=X\setminus F$ 及 $\varepsilon<1$，得到 $S_h\subset U$，矛盾。若 $a$ 在极值点集的闭包中，每个开邻域先取其中的极值点再同法构造 $h$。反之，$S_h\subset U$ 加上 d) 保证 $U$ 含极值点。

**f)** 两圆周的凸包等于线段 $[-1,1]\times\{0\}$ 与闭单位圆盘的 Minkowski 和。线性函数的最小点可直接在该和中求出：有非零水平系数时，选相应一端圆心，且圆盘上的唯一最小点使所得点在外半圆且 $|\xi|>1$；水平系数为零而竖直系数非零时，最小面是顶边或底边，端点恰为 $(\pm1,\pm1)$。因此外半圆的非端点是凸包的暴露点，各端点则是某个线段面的两个端点，故也是极值点。其余圆周点都在凸包的内部，且可用两个凸包中不同点表示为一个非平凡凸组合，再把两点写成圆周有限凸组合，故有非 Dirac 表示测度。反之，凸包极值点的任何重心表示必为点质量：否则可沿取值非恒定的连续线性泛函分割测度，获得重心的一个非平凡凸分解。这里仿射函数构成线性空间，比较正是重心相等，因而得到题述的极值点集。

一个仿射函数若在 $a=(1,1)$ 达到最小值，则水平系数必为零，因为在右圆上顶点的水平切向导数须为零。它也在 $(-1,1)$ 达到最小值。因此取不含 $(-1,1)$ 的 $U$，得到所说不能在 $a$ 精确取零的结论。同理只有当 $(-1,1)$ 同时达到最小值时，$(1,1)$ 才可能是极值最小点，反向亦然。故分别删去任一点仍是边；删去两点后，函数 $(\xi,\eta)\mapsto-\eta$ 没有剩余极值最小点，故交集不是边。最小的边若存在，必含于该交集，因而不存在。

**g)** 按有正有负的所有乘积理解时，等式一般不成立，甚至有限连续情形已有反例。令 $X=\{0,1\}$、$\mathcal P$ 由所有常数和坐标函数 $p(x)=x$ 组成，$Y$ 为单点，$\mathcal Q$ 为所有常数。则 $\varepsilon_0\prec\varepsilon_1$，故 $1$ 非 $\mathcal P$-极值点。但 $\mathcal H$ 包含 $p$ 与 $-p$，所以它的比较要求重心坐标相等，两点均为 $\mathcal H$-极值点。有无穷值且允许负因子时，乘积还可能不属于所给下半连续类。

若将测试函数取为非负的 $f\otimes g$（$f\in\mathcal P'$、$g\in\mathcal Q'$），并加上所有有限常数，则结论成立。此时以 $1$ 作一个因子可检测每个边缘测度的比较，因为每个原函数有下界，在加常数后可取成非负函数。若 $x,y$ 都极值，则两个边缘只能是相应点质量，故联合测度必是 $\varepsilon_{(x,y)}$。若 $x$ 非极值，取 $\lambda\ne\varepsilon_x$ 且 $\lambda\prec\varepsilon_x$，则 $\lambda\otimes\varepsilon_y$ 在每个非负乘积测试下都在 $\varepsilon_{(x,y)}$ 以下，故 $(x,y)$ 非极值；$y$ 非极值时同理。若原来两个测试类均为有限连续函数的线性空间，则测试比较已经是等式，同一边缘论证对所有带符号的乘积也成立。

---
