## 题面

仅在习题 1 至 5 中，K 表示一个完备的非阿基米德、非离散的赋值域，其赋值记为 $x \mapsto |x|$ 。我们还用 $\mathrm{G} \subset \mathbf{R}_{+}^{*}$ 表示 $\mathrm{K}^{*}$ 在映射 $x \mapsto |x|$ 下的像。所考虑的巴拿赫空间都是 $\mathrm{K}$ 上的巴拿赫空间。

设 X 是 $C^{r}$ 类（$1 \leqslant r \leqslant \infty$）微分流形，仿紧且局部有限维，并设 E 是 X 上的 $C^{r}$ 类向量丛，局部有限维。证明空间 $\mathcal{S}^{r}(\mathrm{X};\mathrm{E})$ 具有逼近性质。

## 解答

先证坐标开集 $\Omega\subset\mathbb R^d$ 上 $C^r(\Omega;\mathbb K^m)$ 的结论。取待控制的紧坐标集 $L\subset\Omega$、有限求导阶 $s\le r$，及函数空间中的紧集 $\mathcal K$。选光滑截断 $\chi$，在 $L$ 的某邻域上等于 $1$，支撑紧含于 $\Omega$。对 $f\in\mathcal K$ 将 $\chi f$ 零延拓至 $\mathbb R^d$，然后以标准磨光核卷积。当尺度趋零，所得函数在 $L$ 上以 $C^s$ 半范数一致逼近 $f$，且关于 $f\in\mathcal K$ 一致：各阶至多 $s$ 的导函数在相关紧集上一致有界和等度连续，因为它们组成连续像的紧集。

固定足够小的磨光尺度，把卷积
$$
\int_{\mathbb R^d}\eta_\delta(x-y)\chi(y)f(y)\,dy
$$
按 $y$ 作有限 Riemann 和。对 $x\in L$、$f\in\mathcal K$ 和 $x$ 的各阶至多 $s$ 的导数，求积误差一致趋零，因为相应被积函数在固定的紧 $y$ 域上一致等度连续。Riemann 和作为 $f$ 的函数是有限秩连续线性算子，只用有限个点值。因此局部的逼近性质成立，多分量情形逐分量同理。

在 $X$ 上取局部有限 $C^r$ 单位分割 $(\rho_i)$，从属于坐标且平凡化的开覆盖 $(U_i)$，有 $\operatorname{supp}\rho_i\subset U_i$。给定截面空间中的紧集 $\mathcal K$ 以及有限个要求控制的紧坐标集与有限导数阶，令 $L$ 是这些底空间紧集之并。只有有限个 $\operatorname{supp}\rho_i$ 与 $L$ 相交。对每个相关 $i$，把截面限制至 $U_i$ 并取平凡化坐标，所得 $\mathcal K$ 的像仍紧。用上面的局部算子在 $L\cap\operatorname{supp}\rho_i$ 上及所需阶数内近似恒等，乘以 $\rho_i$ 后延零，再对这些有限个 $i$ 求和。各步骤连续线性，且每个局部近似有限秩，故所得全局算子有限秩。由有限次变换公式与乘积法则，可把各局部误差选得足够小，保证所有指定的紧坐标半范数上一致逼近；在那里原截面恰是相同的 $\rho_i$ 局部截面之和。由于截面的 $C^r$ 拓扑由这些紧坐标半范数定义，得到逼近性质。

---
