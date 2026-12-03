## 题面

**a)** 设 g 为定义在 R 的紧区间 [a, b] 上的一个有限数值函数。称 g 在 I 中的右展集（相应地，左展集）为这样的 $x \in I$ 所成之集：存在 $y \in I$，使 x < y（相应地，x > y）且 $g(x) < g(y)$。证明：若 g 连续，则 g 在 I 中的右（相应地，左）展集在 I 中是开的，并且，若 ] $\alpha, \beta[$ 是该集的一个连通分支 $^{1}$，则 $g(\alpha) = g(\beta)$，且 $g(x) \leqslant g(\alpha)$（对 $\alpha < x < \beta$）。

**b)** 设 $r_1, r_2$ 为使 $0 \leqslant r_1 < r_2$ 的两个实数。设 $g$ 为 I 上的一个递增连续函数；设 $E'$ 为 $g(x) - r_1x$ 在 I 中的左展集，设 $E''$ 为 $g(x) - r_2x$ 在 $E'$ 的每个连通分支的闭包所成各个区间中的右展集的并。若 $\mu$ 为 I 上的 Lebesgue 测度，试利用 a) 证明 $\mu(E'') \leqslant \frac{r_1}{r_2} \mu(E')$。

**c)** 称在点 $x \in I$ 处，有限数值函数 $f$（定义在 $I$ 上）的右上导数与右下导数为下列各数

$$
\begin{array}{l} \mathrm{D} _ {r} ^ {+} f (x) = \operatorname * {l i m s u p} _ {h \to 0,   h > 0} \left(f (x + h) - f (x)\right) / h \\ \mathrm{D} _ {r} ^ {-} f (x) = \operatorname * {l i m i n f} _ {h \to 0,   h > 0} \left(f (x + h) - f (x)\right) / h. \end{array}
$$

类似地，称 $f$ 在点 $x$ 处的左上导数与左下导数为下列各数

$$
\begin{array}{l}\mathrm{D} _ {l} ^ {+} f (x) = \underset {h \rightarrow 0, h <   0} {\lim \sup} \left(f (x + h) - f (x)\right) / h\\\mathrm{D} _ {l} ^ {-} f (x) = \underset {h \rightarrow 0, h <   0} {\lim \inf} \left(f (x + h) - f (x)\right) / h.\end{array}
$$

证明：若 $f$ 连续且递增，则使 $x \in I$ 且 $\mathrm{D}_r^+ f(x) = +\infty$ 的点所成之集与使 $x \in I$ 且 $\mathrm{D}_l^- f(x) < \mathrm{D}_r^+ f(x)$ 的点所成之集对 $\mu$ 的测度为零（对每个有理数 $r > 0$（相应地，对每对有理数 $(r_1, r_2)$，其中 $0 \leqslant r_1 < r_2$），考察使 $x \in I$ 且 $\mathrm{D}_r^+ f(x) > r$ 的点所成之集（相应地，使 $\mathrm{D}_l^- f(x) < r_1$ 与 $\mathrm{D}_r^+ f(x) > r_2$ 同时成立的点），并应用 $b$））。由此推出，对几乎每个 $x \in I$，$f$ 都有一个有限导数（“Lebesgue 定理”）（把前面的结果也应用于 $-f(-x)$）。

## 解答

---
