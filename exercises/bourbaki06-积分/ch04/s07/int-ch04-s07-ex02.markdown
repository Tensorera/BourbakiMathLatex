## 题面

设 X 是紧空间，P 是 X 上取值于 $]-\infty,+\infty]$ 的下半连续数值函数所成的集。假定 P 包含有限常数；对每个函数 $h\in P$ 及 X 上每个正测度 $\mu$ ，$\mu^{*}(h)$ 有定义且 $>-\infty$ （§4 习题 5）。

**a)** 对两个正测度 $\mu, \nu$ （$X$ 上的），把 $\mu \prec \nu$ 定义为：$\mu^{*}(h) \leqslant \nu^{*}(h)$ 对每个函数 $h \in \mathcal{P}$ 成立。试证关系 $\mu \prec \nu$ 是 $\mathcal{M}_{+}(X)$ 上的一个预序关系；它蕴涵 $\mu(1) = \nu(1)$ 、$c\mu \prec c\nu$ （对一切 $c > 0$ ），以及 $\mu + \lambda \prec \nu + \lambda$ 对每个测度 $\lambda \in \mathcal{M}_{+}(X)$ 成立。

**b)** 假定 $\mathcal{P} + \mathcal{P} \subset \mathcal{P}$ ，且 $c \cdot \mathcal{P} \subset \mathcal{P}$ 对 $c > 0$ 成立。设 $\mu$ 是 $X$ 上一个正测度，$f$ 是 $\mathcal{C}(X; \mathbf{R})$ 中一个函数。用 $Q_f$ 表示函数 $h \geqslant f$ （$\mathcal{P}$ 中的）所成的集，用 $M_\mu$ 表示测度 $\lambda \in \mathcal{M}_+(X)$ （满足 $\lambda \prec \mu$ 者）所成的集。试证

$$
\sup _ {\lambda \in \mathrm{M} _ {\mu}} \lambda (f) = \inf _ {h \in \mathrm{Q} _ {f}} \mu^ {*} (h).
$$

（对每个函数 $g \in \mathcal{C}(\mathrm{X};\mathbf{R})$ ，令 $p(g) = \inf_{h \in \mathrm{Q}_g} \mu^*(h)$ 。试证：$p(g + g') \leqslant p(g) + p(g')$ 与 $p(cg) = c \cdot p(g)$ 对 $g, g'$ （$\mathcal{C}(\mathrm{X};\mathbf{R})$ 中的）及 $c > 0$ 成立；另一方面证明 $\mathrm{M}_{\mu}$ 恰与满足下列条件的测度 $\lambda \in \mathcal{M}_{+}(\mathrm{X})$ 所成之集相同：对每个函数 $g \in \mathcal{C}(\mathrm{X};\mathbf{R})$ 有 $\lambda(g) \leqslant p(g)$ ，然后应用 Hahn-Banach 定理得出结论。）若 $\mathcal{P}$ 中函数连续且 $S_0(f)$ 是 $Q_f$ 的下包络，则也有 $\mu(S_0(f)) = \sup \lambda(f)$ 。

$$
\lambda \in \mathrm{M} _ {\mu}
$$

**c)** 若集 $\mathcal{P}_0$ （由 $\mathcal{P}$ 中在 X 上连续且有限的函数组成）在 $\mathcal{C}(\mathrm{X};\mathbf{R})$ 中完全，则关系 $\mu \prec \nu$ 是 $\mathcal{M}_{+}(\mathrm{X})$ 上的一个序关系。若测度 $\nu \in \mathcal{M}_{+}(\mathrm{X})$ 对此序关系是极大的，则每个测度 $\nu'$ （满足 $0 \leqslant \nu' \leqslant \nu$ 者，对通常的序）也是极大的（用反证法并利用 $a$ )）。若 $\mathcal{P}_0 = \mathcal{P}$ 且 $\mathcal{P}$ 完全，则关于序关系 $\mu \prec \nu$ 的每个递增有向集对此关系在 $\mathcal{M}_{+}(\mathrm{X})$ 中有上确界；特别地，$\mathcal{M}_{+}(\mathrm{X})$ 对此关系是归纳的。

**d)** 假定 $\mathcal{P}$ 中函数连续且有限，$\mathcal{P}$ 在 $\mathcal{C}(\mathrm{X};\mathbf{R})$ 中完全，且 $\mathcal{P} + \mathcal{P} \subset \mathcal{P}$ 与 $c \cdot \mathcal{P} \subset \mathcal{P}$ 对一切 $c > 0$ 成立。对每个函数 $f \in \mathcal{C}(\mathrm{X};\mathbf{R})$ ，用 $\mathrm{S}(f)$ 表示函数 $h \in -\mathcal{P}$ （满足 $f \leqslant h$ ）的下包络；对每个 $\varepsilon > 0$ ，用 $\mathrm{K}_{f,\varepsilon}$ 表示由 $x \in \mathrm{X}$ （使 $\mathrm{S}(f)(x) \geqslant f(x) + \varepsilon$ 者）组成的集。试证下列条件等价：

$\alpha)$ 测度 $\mu \in \mathcal{M}_{+}(\mathrm{X})$ 关于序关系 $\lambda \prec \lambda'$ 是极大的。

$\beta)$ 对每个函数 $f \in \mathcal{C}(\mathrm{X}; \mathbf{R})$ ，$\mu(\mathrm{S}(f)) = \mu(f)$ 。

$\beta^{\prime})$ 对每个函数 $f \in \mathcal{P}$ ，$\mu(\mathrm{S}(f)) = \mu(f)$ 。

$\gamma)$ 对每个函数 $f \in \mathcal{C}(\mathrm{X}; \mathbf{R})$ 及每个 $\varepsilon > 0$ ，$\mu(\mathrm{K}_{f,\varepsilon}) = 0$ 。

$\gamma^{\prime})$ 对每个函数 $f\in \mathcal{P}$ 及每个 $\varepsilon >0$ ，$\mu (\mathrm{K}_{f,\varepsilon}) = 0$

（把 b) 应用于 $-\mathcal{P}$ 。）

**e)** 在 $d$ ) 的假设下，试证：若 $\mu$ 与 $\mu'$ 是 $X$ 上对关系 $\prec$ 极大的两个正测度，则 $\mu + \mu'$ 亦然。由此推出：对此序关系极大的正测度所成之集对通常的序关系 $\leqslant$ 是一个格。

## 解答

**a)** 各 $h$ 下半连续且不取 $-\infty$，故在紧空间上有有限下界（可能恒为 $+\infty$）。其积分有定义，并对正测度可加及正齐次。逐项比较积分给出反身性、传递性、正齐次及与 $\lambda$ 相加后的比较。用常数 $1,-1$ 得质量相等。

**b)** 令 $p(g)=\inf\{\mu^*(h):h\in\mathcal P,\ h\ge g\}$。常数上界给出有限上界，而 $p(g)\ge\mu(g)$ 给出有限下界。对两组上界相加并取下确界得次可加性；正比例缩放给出正齐次性。若 $\lambda\prec\mu$，则 $\lambda(g)\le p(g)$。反之，若此式对所有连续 $g$ 成立，则对每个 $h\in\mathcal P$ 和每个连续 $g\le h$，有 $\lambda(g)\le p(g)\le\mu^*(h)$。对所有这样的 $g$ 取上确界，由下半连续性得 $\lambda^*(h)\le\mu^*(h)$。因此确得所称刻画。

Hahn–Banach 定理给出连续函数空间上的实线性形式 $L\le p$ 且 $L(f)=p(f)$。它为正，因为对 $g\ge0$ 有 $p(-g)\le0$，故 $L(-g)\le0$。它由正 Radon 测度 $\lambda$ 表示，且 $\lambda\prec\mu$，即得第一公式，事实上上确界达到。

末句若仅假设 $\mathcal P$ 连续并不成立。取三点空间 $\{0,1,2\}$，令 $\mathcal P$ 为仿射函数的限制，$f(0)=f(2)=0,f(1)=1$，$\mu=(\varepsilon_0+\varepsilon_2)/2$。两个仿射上界 $x$ 与 $2-x$ 的逐点最小值已是 $f$，故 $S_0(f)=f$，$\mu(S_0(f))=0$。但每个仿射上界 $h$ 有 $\mu(h)=h(1)\ge1$，所以 $p(f)=1$。若另有 $\mathcal P$ 对有限逐点最小值封闭，则 $Q_f$ 向下有向，此时积分确可与下包络交换。具体地，对一个初始上界 $h_0$，把 $h_0-S_0(f)$ 写成递增有向族 $h_0-h$（取 $h\le h_0$）的上包络。其积分为这些连续函数的积分上确界，从而得等式。

**c)** 双向比较意味着两测度在 $\mathcal P_0$ 上相等，由其线性张成稠密及连续性，得到测度相等。若 $\nu'\prec\lambda$ 且 $0\le\nu'\le\nu$，则 $\nu=\nu'+(\nu-\nu')\prec\lambda+(\nu-\nu')$。若 $\nu$ 极大，右边等于 $\nu$，故 $\lambda=\nu'$。对递增有向网，各测度质量等于同一个 $m$，因而它们位于淡紧的正质量 $m$ 集内。取聚点 $\rho$。每个连续 $h\in\mathcal P$ 的积分沿网递增，故 $\rho(h)$ 等于其上确界。这样 $\rho$ 为上界，且任意其他上界都在 $\rho$ 以上，故为所求上确界。

**d)** 将 b) 应用于 $-\mathcal P$，得
$$
p_{-\mathcal P}(f)=\sup_{\mu\prec\nu}\nu(f).
$$
因此极大性的正确一般判据为 $p_{-\mathcal P}(f)=\mu(f)$ 对一切连续 $f$ 成立。实际上只要求对 $f\in\mathcal P$ 成立也足够，因为任何 $\nu$ 在 $\mu$ 以上时，其全部 $\mathcal P$ 积分便相等，再用 c)。总有 $f\le S(f)$ 且 $\mu(S(f))\le p_{-\mathcal P}(f)$。故 $\alpha$ 蕴含 $\beta$；$\beta$ 与 $\gamma$ 等价，$\beta'$ 与 $\gamma'$ 也等价，因为 $S(f)-f\ge0$，且这些上水平集为闭集。若补上 $\mathcal P$ 对有限逐点最大值封闭，则 $-\mathcal P$ 对最小值封闭，用 b) 已证的有向积分交换即得全部等价。

一般情形缺此条件。取四点空间，记 $r(h)=h(3)+h(4)-h(1)-h(2)$，令 $\mathcal P=\{h:r(h)\ge0\}$。它含常数并张成全空间。由正、负属于核的函数可知 $\mu\prec\nu$ 等价于 $\nu-\mu=a(-\varepsilon_1-\varepsilon_2+\varepsilon_3+\varepsilon_4)$ 且 $a\ge0$。所以 $\mu=\varepsilon_1+\varepsilon_2$ 不极大。但对任意 $f,x$，在 $\{1,2\}\setminus\{x\}$ 中一处把 $f$ 提高足够多，即得 $h\in-\mathcal P$、$h\ge f$ 且 $h(x)=f(x)$。因此 $S(f)=f$，该 $\mu$ 满足其余四个条件。

**e)** 上述四点例中，$\varepsilon_1$ 与 $\varepsilon_2$ 都极大，而它们的和不极大。实际上任何通常序上同时支配它们的测度，均可减去两点各一小份质量再加到另外两点，从而不极大，故连共同上界也不存在。若补上 d) 的有限最大值封闭条件，则由 $\beta$ 对测度可加知极大测度的和极大。由 c) 的遗传性，通常序下 $\mu\wedge\mu'$ 与 $\mu\vee\mu'$ 都极大，因为二者均正且小于等于 $\mu+\mu'$。这就给出补充条件下的格结论。

---
