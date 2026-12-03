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

---
