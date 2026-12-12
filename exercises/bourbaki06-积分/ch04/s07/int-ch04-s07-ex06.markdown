## 题面

设 X 是非空紧空间，H 是 $\mathcal{C}(X;R)$ 的包含常数且分离 X 的点的线性子空间。于是，由 H 定义的（习题 2）关系 $\lambda \prec \mu$ 是一个等价关系，且习题 3 意义下的 H-极值点与第 3 号意义下的 H-极值点相同。

设 $\mathbf{F}$ 是 $\mathbf{X}$ 的包含 $\operatorname{Ch}_{\mathcal{H}}(\mathbf{X})$ 的闭子集；对每个 $x \in \mathbf{X}$ ，用 $\mathcal{M}_x^{\mathrm{F}}$ 表示正测度 $\mu$ （在 $\mathbf{X}$ 上、总质量为 1、使 $\varepsilon_x \prec \mu$ 且 $\operatorname{Supp}(\mu) \subset \mathbf{F}$ ）所成之集；为使 $\varepsilon_x \in \mathcal{M}_x^{\mathrm{F}}$ ，必须且只须 $x \in \mathbf{F}$ ；关系 $x \in \operatorname{Ch}_{\mathcal{H}}(\mathbf{X})$ 等价于 $\mathcal{M}_x^{\mathrm{F}} = \{\varepsilon_x\}$ 。对每个有界数值函数 $f$ （定义在 $\mathbf{F}$ 上）及每个 $x \in X$ ，令

$$
\overline {{\mathrm{H}}} _ {x} ^ {\mathrm{F}} (f) = \inf _ {f \leqslant h | \mathrm{F}, h \in \mathscr {H}} h (x), \quad \underline {{\mathrm{H}}} _ {x} ^ {\mathrm{F}} (f) = - \overline {{\mathrm{H}}} _ {x} ^ {\mathrm{F}} (- f) = \sup _ {f \geqslant h | \mathrm{F}, h \in \mathscr {H}} h (x),
$$

它们都是有限数。

**a)** 试证：映射 $f \mapsto \overline{\mathrm{H}}_x^{\mathrm{F}}(f)$ （$\mathcal{C}(\mathrm{F};\mathbf{R})$ 到 $\mathbf{R}$ 中的映射）是递增的、正齐次的且凸的。若 $h \in \mathcal{H}$ ，则 $\overline{\mathrm{H}}_x^{\mathrm{F}}(h) = h(x)$ 。

**b)** 对每个 $x \in X$ 、每个测度 $\mu \in \mathcal{M}_x^{\mathrm{F}}$ 及每个函数 $f \in \mathcal{C}(\mathrm{F};\mathbf{R})$ ，有 $\underline{\mathrm{H}}_x^{\mathrm{F}}(f) \leqslant \int f d\mu \leqslant \overline{\mathrm{H}}_x^{\mathrm{F}}(f)$ 。反之，若对函数 $f_0 \in \mathcal{C}(\mathrm{F};\mathbf{R})$ ，$\gamma$ 是使 $\underline{\mathrm{H}}_x^{\mathrm{F}}(f_0) \leqslant \gamma \leqslant \overline{\mathrm{H}}_x^{\mathrm{F}}(f_0)$ 的实数，则存在测度 $\mu \in \mathcal{M}_x^{\mathrm{F}}$ 使 $\gamma = \int f_0 d\mu$ 。

**c)** 试证：对函数 $g \in \mathcal{C}(\mathrm{X};\mathbf{R})$ ，下列条件等价：

$\alpha)$ 对每个 $x \in X$ 及每个测度 $\mu \in \mathcal{M}_x^{\mathrm{F}}$ ，有 $g(x) = \int g d\mu$ 。

$\beta)$ 对每个 $x \in \mathrm{X}$ ，$\underline{\mathrm{H}}_x^{\mathrm{F}}(g|\mathrm{F}) = \overline{\mathrm{H}}_x^{\mathrm{F}}(g|\mathrm{F}) = g(x)$ 。

$\gamma)$ 对每个 $\varepsilon > 0$ ，存在两个有限序列 $(h_i'), (h_j'')$ （$\mathcal{H}$ 中的函数），使得令 $h' = \sup(h_i')$ ，$h'' = \inf(h_j'')$ ，就有 $h' \leqslant g \leqslant h''$ 且 $h'' - h' \leqslant \varepsilon$ 。

（为证 $\beta$ ) 蕴含 $\gamma$ ，按 GT, X, §4 第 1 号命题 2 的方式论证。）

当函数 $g \in \mathcal{C}(\mathrm{X};\mathbf{R})$ 具有前述等价性质时，称它为 $\mathcal{H}$ -调和的；$\mathcal{H}^c$ （$\mathcal{H}$ -调和函数所成之集）是 $\mathcal{C}(\mathrm{X};\mathbf{R})$ 的包含 $\mathcal{H}$ 的闭线性子空间；它与所考虑的闭集 $\mathrm{F} \supset \mathrm{Ch}_{\mathcal{H}}(\mathrm{X})$ 无关。我们有 $(\mathcal{H}^c)^c = \mathcal{H}^c$ ，且 $\mathcal{M}_+(\mathrm{X})$ 中由 $\mathcal{H}^c$ 定义的等价关系与关系 $\lambda \prec \mu$ （由 $\mathcal{H}$ 所定义）相同；从而 $\mathrm{Ch}_{\mathcal{H}^c}(\mathrm{X}) = \mathrm{Ch}_{\mathcal{H}}(\mathrm{X})$ 。映射 $g \mapsto g|\mathrm{F}$ 是 $\mathcal{H}^c$ 到它在 $\mathcal{C}(\mathrm{F};\mathbf{R})$ 中的像上的严格递增等距（因而该像是 $\mathcal{C}(\mathrm{F};\mathbf{R})$ 的闭子空间）。

**d)** 取 X 为 R 中区间 $[0,1]$ ，取 H 为 R 上二次多项式在 X 上的限制所成的向量空间。试证 $H^{c}$ 不同于闭包 $\overline{H}$ （H 在 $\mathcal{C}(X;R)$ 中的闭包）。

**e)** 试证：为使 $\mathrm{Ch}_{\mathcal{H}}(\mathrm{X}) = \mathrm{X}$ ，必须且只须 $\mathcal{H}^c = \mathcal{C}(\mathrm{X};\mathbf{R})$ （为证条件是必要的，利用 $b$ )）。

**f)** 试证：若 $\mathcal{H}$ 是格序的（换言之，是一个 Riesz 空间），则 $\mathcal{H}^c = \overline{\mathcal{H}}$ 。举出一个 $\mathcal{H}$ 非格序而 $\mathcal{H}^c = \overline{\mathcal{H}}$ 的例子。

**g)** 设 $\mathcal{E}_{\mathcal{H}}$ 是 $\mathcal{C}(\mathrm{X};\mathbf{R})$ 中包含 $\mathcal{H}$ 的最小闭子集，使 $\inf (u,v)$ （$\mathcal{E}_{\mathcal{H}}$ 中任意两个函数的下包络）属于 $\mathcal{E}_{\mathcal{H}}$ 。试证下列性质等价：

$\alpha)$ $f\in \mathcal{E}_{\mathcal{H}}$

$\beta)$ 对每个 $x \in X$ 及每个测度 $\mu \in \mathcal{M}_x^X$ ，$\int f d\mu \leqslant f(x)$ ；

$\gamma)\ \overline{\mathrm{H}}_{x}^{\mathrm{X}}(f) = f(x)\ \text{对于每个 } x \in \mathrm{X};$

$\delta)$ 对每个 $\varepsilon > 0$ ，存在有限序列 $(h_i)$ （$\mathcal{H}$ 中的函数），使 $f \leqslant \inf(h_i) \leqslant f + \varepsilon$ 。

（为证 $\beta$ ) 蕴含 $\gamma$ ，利用 $b$ 。）

由此推出 $\mathcal{E}_{\mathcal{H}}$ 是一个尖凸锥，且 $\mathcal{E}_{\mathcal{H}} \cap (-\mathcal{E}_{\mathcal{H}}) = \mathcal{H}^c$ 。试证 $\mathcal{E}_{\mathcal{H}}$ 中每个函数在 $X$ 中的下确界都在 $\mathrm{Ch}_{\mathcal{H}}(X)$ 的至少一个点上达到。

## 解答

记 $i(x)(h)=h(x)$，将 $X$ 嵌入 $\mathcal H'$ 的弱对偶拓扑。因为 $\mathcal H$ 分点且含常数，习题 3(d)、(e) 表明每个 $h$ 的最大值在 $F$ 上达到。分离定理遂给出 $i(X)$ 包含在 $i(F)$ 的闭凸包内。后者正是 $F$ 上概率测度经 $\lambda\mapsto(h\mapsto\lambda(h|F))$ 的像，因为该像是紧凸集，且有限点质量的凸组合淡稠密。因此每个 $\mathcal M_x^F$ 非空。$i(x)$ 是这个闭凸包的极值点当且仅当表示 $x$ 的概率测度只有 $\varepsilon_x$。一方面，非极值分解给出两个不同像的表示测度再混合；另一方面，对非点质量的表示测度，沿一个在其支集上不恒定的 $h$ 分割，就得到非平凡分解。这同时对 $X$ 与 $F$ 上的表示成立，证明了题首关于极值点与纤维的断言。

**a)** 记 $p(f)=\overline H_x^F(f)$。上方由常数控制，下方由任一 $\lambda\in\mathcal M_x^F$ 的 $\lambda(f)$ 控制，故有限。包含关系、缩放及相加相应上界，分别给出单调性、正齐次性、次可加性，后两者给出凸性。若 $h\in\mathcal H$，它自身是其上界，而所有可用的 $h_1\ge h$ 于 $F$ 均满足 $h_1(x)\ge h(x)$，见于任一表示测度的积分。故 $p(h|F)=h(x)$。

**b)** 对每个表示测度，积分保持逐点上下界，故落在给定区间。反之在 $\mathbf R f_0$ 上取线性形式 $tf_0\mapsto t\gamma$，它由 $p$ 支配，负数 $t$ 的情形正是下界条件。$f_0=0$ 时取零空间即可。由 Hahn–Banach 延拓为 $C(F)$ 上的 $L\le p$。因 $p(-f)\le0$ 当 $f\ge0$，$L$ 为正；比较 $h|F$ 及 $-h|F$ 得 $L(h|F)=h(x)$，尤其 $L(1)=1$。其 Radon 表示即为所求测度。

**c)** b) 给出 $\alpha\Leftrightarrow\beta$。设 $\beta$，在每个 $x$ 取 $h_x',h_x''\in\mathcal H$ 在 $F$ 上夹住 $g$ 且在 $x$ 处与 $g(x)$ 各相差小于 $\varepsilon/4$。由 $\alpha$，用每一点的表示测度积分，这两个上下界在全 $X$ 都成立。连续性保证二者之差在 $x$ 的一个邻域小于 $\varepsilon$。以有限个这样的邻域覆盖 $X$，取各下界的最大及上界的最小得 $\gamma$。若有 $\gamma$，两包络的值分别在 $h'(x)$ 与 $h''(x)$ 之间，也夹着 $g(x)$，令 $\varepsilon\to0$ 得 $\beta$。

由 $\alpha$ 知 $\mathcal H^c$ 是闭线性空间且含 $\mathcal H$，由 $\gamma$ 知它与 $F$ 无关。取 $F=X$，$\alpha$ 表明用 $\mathcal H^c$ 与用 $\mathcal H$ 表示任一点 $x$ 所得的概率测度相同。这证明 $(\mathcal H^c)^c=\mathcal H^c$ 以及两者的极值点相同。对任意两个正测度的等价关系则一般不同：取 $X$ 为正方形四个顶点，$\mathcal H$ 为仿射函数的限制。四点都是极值点，故每个函数都调和，$\mathcal H^c=C(X)$。两条对角线端点各取等权得到相同的仿射积分，但这两个测度不同，故不能在 $\mathcal H^c$ 上等值。这给出题中该断言的反例。

最后，对 $g\in\mathcal H^c$，它在每点是 $g|F$ 在某概率测度下的平均，故 $\|g\|_{\infty,X}=\|g\|_{\infty,F}$，且在 $F$ 上非负当且仅当在全 $X$ 非负。于是限制是保序且反映次序的线性等距，像闭。

**d)** 若 $\lambda$ 表示 $x$，则多项式 $(y-x)^2$ 在 $\mathcal H$ 中，积分为零迫使 $\lambda=\varepsilon_x$。故所有点极值，$\mathcal H^c=C([0,1])$，而 $\overline{\mathcal H}=\mathcal H$ 只有三维。

**e)** 若全是极值点，取 $F=X$ 时 $\alpha$ 对任意 $g$ 成立。反之，若每个连续 $g$ 调和，则每个表示测度在所有连续函数上的积分都等于在 $x$ 的值，故必为 $\varepsilon_x$。

**f)** 此处格序指 $\mathcal H$ 自身的序。由习题 7(d) 的独立论证，在 $S=\overline{\operatorname{Ch}_{\mathcal H}(X)}$ 上的点值都是格同态，所以 $\mathcal H|S$ 是逐点子格。它含常数且分点，格型 Stone–Weierstrass 定理给出它在 $C(S)$ 中稠密。由 c) 的等距性，任一调和函数可在 $S$ 上逼近，并从而在 $X$ 上一致逼近，故 $\mathcal H^c=\overline{\mathcal H}$。

反例取整个正方形 $X=[0,1]^2$，$\mathcal H$ 为仿射函数。调和函数对每个两点重心表示都满足仿射等式，因而自身仿射，故 $\mathcal H^c=\mathcal H=\overline{\mathcal H}$。但坐标函数 $x,y$ 没有仿射上确界：若有，它必夹在 $\max(x,y)$ 与 $\min(1,x+y)$ 之间，因为 $1$ 和 $x+y$ 均为上界。四个顶点处它就只能取 $0,1,1,1$，这不是仿射函数的顶点值。

**g)** 满足 $\beta$ 的函数含 $\mathcal H$，并对一致极限及逐点有限最小值封闭。例如 $\int\min(f,g)\le\min(\int f,\int g)\le\min(f(x),g(x))$。故 $\alpha\Rightarrow\beta$。由 b) 的端点可达性，$\beta\Rightarrow\gamma$，因为 $\varepsilon_x$ 是一个允许的测度。再从 $\gamma$ 对每点选一个在全 $X$ 支配 $f$ 且在该点比 $f+\varepsilon$ 小的 $h$，取有限邻域覆盖及相应最小值，得 $\delta$。最后 $\delta$ 直接给出一致逼近，故有 $\alpha$。

从 $\beta$ 可见 $\mathcal E_{\mathcal H}$ 是凸锥，同时对 $f,-f$ 应用 $\beta$ 得 $\mathcal E_{\mathcal H}\cap(-\mathcal E_{\mathcal H})=\mathcal H^c$。若“尖”指该交集等于零，则这项字面断言不成立，因为其中已含全部常数。对 $\mathcal E_{\mathcal H}$ 定义的比较 $\lambda\prec\varepsilon_x$，由 $\mathcal H$ 及其负函数作为测试知它恰等价于 $\lambda\in\mathcal M_x^X$，反向由 $\beta$。所以两个函数类有相同的极值点。对包含常数且分点的 $\mathcal E_{\mathcal H}$ 用习题 3(d)，即知其每个函数的最小值在该极值集上取得。

---
