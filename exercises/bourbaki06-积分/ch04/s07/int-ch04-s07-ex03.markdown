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

---
