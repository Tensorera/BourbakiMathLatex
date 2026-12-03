## 题面

设 $n \in \mathbf{N}$。我们用 N 表示 $\mathbf{R}^{n}$ 上的欧几里得范数，并用 $\mu$ 表示 $\mathbf{R}^{n}$ 的每个开子集上的勒贝格测度。设 $\Delta$ 是微分算子

$$
\Delta = - \sum_ {i = 1} ^ {n} \partial_ {i} ^ {2}
$$

将它视为 $\mathcal{D}'(\mathbf{R}^{n})$ 的自同态。

对 $k \in \mathbf{R}$ ，我们用 $\mathrm{S}^k(\mathbf{R}^n)$ 表示这样的缓增广义函数 $f$ （$\mathcal{S}'(\mathbf{R}^n)$ 中的）所成的空间：$(1 + \mathrm{N}^k)\mathcal{F}(f)$ 属于 $\mathrm{L}^2(\mathbf{R}^n)$ 。

设 $U \subset R^{n}$ 是 $R^{n}$ 的开子集。我们用 $\mathrm{S}_{\mathrm{U}}^{k}(\mathbf{R}^{n})$ 表示满足如下条件的广义函数 $f \in \mathcal{D}'(\mathbf{R}^{n})$ 所成的空间：对每个支撑含于 U 的试验函数 $\varphi \in \mathcal{D}(\mathbf{R}^{n})$ ，我们有 $\varphi f \in \mathrm{S}^{k}(\mathbf{R}^{n})$ 。

**a)** 空间 $\mathrm{S}^{k}(\mathbf{R}^{n})$ 赋有内积

$$
\langle f _ {1} \mid f _ {2} \rangle = \int_ {\mathbf {R} ^ {n}} (1 + \mathrm{N} ^ {k}) \overline {{\mathcal {F} (f _ {1})}} \mathcal {F} (f _ {2}) d \mu .
$$

当 $k \in \mathbf{N}$ 时，我们有 $W^{k}(\mathbf{R}^{n}) = S^{k}(\mathbf{R}^{n})$ ，并且这两个巴拿赫空间的范数等价；此外，这时我们有 $W^{k}(\mathbf{R}^{n}) \subset S_{\mathrm{U}}^{k}(\mathbf{R}^{n})$ 。

**b)** $\mathrm{S}^{k}(\mathbf{R}^{n})$ 的对偶通过双线性形式等同于 $\mathrm{S}^{-k}(\mathbf{R}^{n})$

$$
(f, g) \mapsto \int_ {\mathbf {R} ^ {n}} \mathcal {F} (f) (- x) \mathcal {F} (g) (x) d \mu (x)
$$

（对 $(f,g)\in \mathrm{S}^{-k}(\mathbf{R}^n)\times \mathrm{S}^k (\mathbf{R}^n).$）

**c)** 假设 U 是相对紧的。我们有

$$
\bigcup_ {k \in \mathbf {R}} \mathrm{S} _ {\mathrm{U}} ^ {k} (\mathbf {R} ^ {n}) = \mathcal {D} ^ {\prime} (\mathbf {R} ^ {n}).
$$

（设 $f \in \mathcal{D}'(\mathbf{R}^n)$ ；把习题 19 的结果应用于 $\varphi f$ ，其中 $\varphi \in \mathcal{D}(\mathbf{R}^n)$ 在 U 上等于 1。）

$d)$ 设 $k \in \mathbf{R}$ 且 $f \in \mathrm{S}^k(\mathbf{R}^n)$ 。对每个整数 $i$ （满足 $1 \leqslant i \leqslant n$ ），我们有 $\partial_i f \in \mathrm{S}^{k-1}(\mathbf{R}^n)$ 。此外，若 $\Delta(f) \in \mathrm{S}^k(\mathbf{R}^n)$ ，则 $f \in \mathrm{S}^{k+2}(\mathbf{R}^n)$ 。

**e)** 设 $k \in \mathbf{R}$ 且 $f \in \mathrm{S}_{\mathrm{U}}^{k}(\mathbf{R}^{n})$ 。若 $\Delta(f) \in \mathrm{S}_{\mathrm{U}}^{k}(\mathbf{R}^{n})$ ，则 $f \in \mathrm{S}_{\mathrm{U}}^{k+2}(\mathbf{R}^{n})$ 。

$f)$ 设 $k > n/2$ 是实数，$m \in \mathbf{N}$ 是满足 $m < k - n/2$ 的整数。空间 $\mathrm{S}^k(\mathbf{R}^n)$ 含于 $\mathcal{C}^m(\mathbf{R}^n)$ （利用柯西–施瓦茨不等式，验证 $x \mapsto x^\alpha \mathscr{F} f(x)$ 属于 $\mathrm{L}^1(\mathbf{R}^n)$ 对所有 $\alpha \in \mathbf{N}^n$ （满足 $|\alpha| \leqslant m$ ）。然后利用傅里叶反演公式证明 $\mathscr{F}(f)$ 在 $\mathbf{R}$ 上可微。）

$g)$ 设 $k > n/2$ 是实数，$m \in \mathbf{N}$ 是满足 $m < k - n/2$ 的整数。$\mathrm{S}_{\mathrm{U}}^{k}(\mathbf{R}^{n})$ 的元素到 U 的限制属于 $\mathcal{C}^{m}(\mathrm{U})$ （对每个 $x \in \mathrm{U}$ ，验证得到一个良定义的函数 $g \in \mathcal{C}^{m}(\mathrm{U})$ ，它由 $g(x) = (\varphi_{x}f)(x)$ 定义，其中 $\varphi_{x} \in \mathcal{D}(\mathbf{R}^{n})$ 是支撑在 U 中且在 $x$ 的一个邻域中等于 1 的函数；最后验证 $f$ 到 U 的限制等于 $g$ 。）

**h)** 设 $g \in \mathcal{D}'(\mathbf{R}^n)$ 。若 $f \in \mathcal{D}'(\mathbf{R}^n)$ 满足 $\Delta(f) = g$ 且 $g$ 到 U 的限制属于 $\mathcal{C}^\infty(\mathrm{U})$ ，则 $f$ 到 U 的限制属于 $\mathcal{C}^\infty(\mathrm{U})$ （“椭圆正则性定理”）。

## 解答

题面权重须对负指数作修正，并在内积中使用范数权重的平方。以下使用 $\rho(\xi)=(1+|\xi|^2)^{1/2}$，定义 $S^k=\{f:\rho^k\widehat f\in L^2\}$。当 $k\ge0$，这与题面所写的空间一致，范数等价。对于负 $k$，原来的 $1+|\xi|^k$ 在原点附近反而奇异，在无穷远不衰减，不能给出 (b) 和 (c)；例如 $\delta_0$ 的傅里叶变换是常数，乘原权重对任何 $k$ 均不在 $L^2$（$n\ge1$）。以下证明标准 Sobolev 权重对应的各项结论。

**(a)** 映射 $f\mapsto\rho^k\widehat f$ 是到 $L^2$ 的线性双射，因为 $\rho^{-k}$ 与其导数至多多项式增长。把 $L^2$ 内积转移回来，得权重 $\rho^{2k}$ 的 Hilbert 内积。若 $k\in\mathbb N$，由 Plancherel 和 $\widehat{\partial^\alpha f}=(2\pi i\xi)^\alpha\widehat f$，范数 $\sum_{|\alpha|\le k}\|\partial^\alpha f\|_2^2$ 与 $\|\rho^k\widehat f\|_2^2$ 等价，故为 $W^k$。对测试函数乘法可用 Leibniz 公式控制，所以得到所述局部包含。

**(b)** 利用 $\rho(-\xi)=\rho(\xi)$，题示配对即两个 $L^2$ 函数 $\rho^{-k}\widehat f(-\xi)$ 与 $\rho^k\widehat g(\xi)$ 的双线性配对。Riesz 表示定理（对其中一个变量取共轭）给出对偶同构。

后面反复使用如下事实：对任意实数 $s$，若 $\chi$ 是测试函数，则乘 $\chi$ 在 $S^s$ 上有界。因为 $\widehat{\chi f}=\widehat\chi*\widehat f$，而 $\rho(\xi)^s/\rho(\eta)^s\le C_s\rho(\xi-\eta)^{|s|}$，用加权卷积及 Young 不等式即可。

**(c)** 取 $\eta\in C_c^\infty$ 在 $\overline U$ 的邻域等于一。由第 19 题，$\widehat{\eta f}$ 至多多项式增长，故取充分负的 $k$ 可使它乘 $\rho^k$ 平方可积。再由上述乘法事实，$\chi f=\chi\eta f$ 对每个支撑在 $U$ 内的 $\chi$ 都属于 $S^k$。

**(d)** 傅里叶侧乘 $2\pi i\xi_i$ 使阶数下降一。如果 $f$ 及 $\Delta f$ 都在 $S^k$，由于 $\widehat{\Delta f}=4\pi^2|\xi|^2\widehat f$，两个 $L^2$ 条件相加即给 $\rho^{k+2}\widehat f\in L^2$。

**(e)** 对支撑在 $U$ 的 $\chi$，用
$$
\Delta(\chi f)=\chi\Delta f-2\sum_i(\partial_i\chi)\partial_i f+(\Delta\chi)f .
$$
在含 $\chi$ 支撑的一个较大紧集取另一个局部等于一的截断，以便其中的每个乘积都用全空间估计。在已知的 $S^k_{\rm loc}$ 正则性下，右端在 $S^{k-1}$，故 (d) 给 $\chi f\in S^{k+1}$。再用此提高后的局部正则性，右端属于 $S^k$，再次用 (d) 得 $\chi f\in S^{k+2}$。

**(f)** 对 $|\alpha|\le m$，Cauchy–Schwarz 给
$\|\xi^\alpha\widehat f\|_1\le\|\rho^k\widehat f\|_2\,\|\xi^\alpha\rho^{-k}\|_2<\infty$，最后一项有限恰因 $k>|\alpha|+n/2$。傅里叶逆变换因而可在积分内求导到 $m$ 阶，所得连续函数表示 $f$（并非断言 $\widehat f$ 可微）。

**(g)** 在每点选取局部等于一的 $\chi_x$，由 (f)，$\chi_x f$ 有 $C^m$ 代表。两个截断在它们均为一的开集上代表同一分布，因此由连续性，这些代表在该开集上逐点相等。局部拼接给出所述函数，并在每个局部代表 $f|_U$。

**(h)** 在 $U$ 的任意相对紧小开集上，(c) 给出 $f$ 的某个初始阶数，而局部光滑的 $g$ 属于所有局部 $S^k$。迭代 (e) 得到任意高阶，再用 (g) 得 $f$ 在该开集上光滑。此结论覆盖 $U$。

---
