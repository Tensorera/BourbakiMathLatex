## 题面

设 $n \in \mathbf{N}$ 。我们用 $N$ 表示 $\mathbf{R}^n$ 上的欧几里得范数，并用 $\mu$ 表示勒贝格测度。

我们用 $\mathcal{D}_{\mathrm{L}^{1}}(\mathbf{R}^{n})$ 表示 $\mathcal{C}^{\infty}(\mathbf{R}^{n})$ 的向量子空间，其元素是函数 $\varphi$ ，它满足 $\partial^{\alpha}\varphi\in\mathrm{L}^{1}(\mathbf{R}^{n})$ 且 $\partial^{\alpha}\varphi\in\mathcal{C}_{0}(\mathbf{R}^{n})$ 对所有 $\alpha\in\mathbf{N}^{n}$ 。$a)$ 空间 $\mathcal{D}_{\mathrm{L}^{1}}(\mathbf{R}^{n})$ 赋有由半范数

$$
q _ {\alpha} (\varphi) = \int_ {\mathbf {R} ^ {n}} | \partial^ {\alpha} \varphi | d \mu , \quad \alpha \in \mathbf {N} ^ {n},
$$

定义的拓扑后是弗雷歇空间。

**b)** 空间 $\mathcal{D}(\mathbf{R}^n)$ 含于 $\mathcal{D}_{\mathrm{L}^1}(\mathbf{R}^n)$ 且在其中稠密。可以把对偶空间 $\mathcal{D}_{\mathrm{L}^1}'(\mathbf{R}^n)$ （$\mathcal{D}_{\mathrm{L}^1}(\mathbf{R}^n)$ 的）等同于 $\mathcal{D}'(\mathbf{R}^n)$ 的一个子空间。

**c)** 设 $f \in \mathcal{D}'(\mathbf{R}^n)$ 。我们有 $f \in \mathcal{D}_{\mathrm{L}^1}'(\mathbf{R}^n)$ 当且仅当存在有限集 I、族 $(\alpha_i)_{i \in \mathrm{I}}$ （在 $\mathbf{N}^n$ 中）以及族 $(g_i)_{i \in \mathrm{I}}$ （在 $\mathrm{L}^\infty(\mathbf{R}^n)$ 中）使得

$$
f = \sum_ {i \in I} \partial^ {\alpha_ {i}} g _ {i}.
$$

（确定 I 与族 $(\alpha_{i})$ ，使得 $|\langle f,\varphi\rangle |$ 有界，当 $\varphi$ 满足 $q_{\alpha_i}(\varphi)\leqslant 1$ 对所有 $i\in \mathrm{I}$ ；把 $\mathcal{D}_{\mathrm{L}^1}(\mathbf{R}^n)$ 等同于 $\mathrm{L}^1 (\mathbf{R}^n)^m$ 的一个向量子空间，借助映射 $\varphi \mapsto (\partial^{\alpha_i}\varphi)_{i\in \mathrm{I}}$ ，并应用哈恩–巴拿赫定理。）

**d)** 设 $f \in \mathcal{D}'(\mathbf{R}^n)$ 。我们有 $f \in \mathcal{D}_{\mathrm{L}^1}'(\mathbf{R}^n)$ 当且仅当存在具有缓和增长的连续函数 $g$ （在 $\mathbf{R}^n$ 上）以及 $\alpha \in \mathbf{N}^n$ 使得 $f = \partial^\alpha g$。$e)$ 设 $f \in \mathcal{D}'(\mathbf{R}^n)$ 。存在整数 $m \in \mathbf{N}$ 使得 $(1 + \mathrm{N}^2)^{-m/2}f$ 属于 $\mathcal{D}_{\mathrm{L}^1}'(\mathbf{R}^n)$ 。

$f)$ 设 $f \in \mathcal{D}'(\mathbf{R}^n)$ 。我们有 $f \in \mathcal{S}'(\mathbf{R}^n)$ 当且仅当存在有界连续函数 $g\colon \mathbf{R}^n \to \mathbf{C}$ 、整数 $m \in \mathbf{N}$ 以及 $\alpha \in \mathbf{N}^n$ 使得 $f = \partial^\alpha((1 + \mathrm{N}^2)^{m/2}g)$ 。

## 解答

写 $\mathbf1=(1,\ldots,1)$、$\rho(x)=(1+|x|^2)^{1/2}$。

**(a)** 对空间中的 $\varphi$，从各坐标的负无穷逐次积分，得到
$\|\partial^\alpha\varphi\|_\infty\le\|\partial^{\alpha+\mathbf1}\varphi\|_1$。确实，先从有限下端积分，用微积分基本定理，再令这些下端趋向负无穷；余下的边界项因 $\partial^\alpha\varphi\in C_0$ 都趋零。故关于所有 $q_\alpha$ 的 Cauchy 列各阶导数同时在 $L^1$ 及一致范数下收敛。局部一致极限的导数相容，由微积分基本定理可知零阶极限光滑、各阶导数等于相应极限。它们仍属 $L^1\cap C_0$，所以空间完备；可数半范数分离点，故为 Fréchet 空间。

**(b)** 取 $\chi\in C_c^\infty$ 在原点邻域等于一，令 $\chi_R(x)=\chi(x/R)$。Leibniz 公式给出 $\|\partial^\alpha(\chi_R\varphi-\varphi)\|_1\to0$：无导数落在截断上的项由 $L^1$ 尾部控制，其余项有 $R^{-1}$ 因子及某个低阶导数的 $L^1$ 界。故测试函数稠密。其包含是连续的（在每个固定紧支撑台阶上，$L^1$ 半范数由体积乘上确界控制），所以限制在对偶上给出单射到 $\mathcal D'$。

**(c)** 若 $f$ 连续，其绝对值由某个有限族 $q_{\alpha_i}$ 的和控制。通过 $\varphi\mapsto(\partial^{\alpha_i}\varphi)_i$ 得到 $(L^1)^I$ 的子空间上的有界泛函（上界保证良定义）。Hahn–Banach 延拓和 $(L^1)'=L^\infty$ 给出配对和 $\sum_i\int h_i\partial^{\alpha_i}\varphi$，从而取 $g_i=(-1)^{|\alpha_i|}h_i$ 即得分布表达。反向由同一积分估计成立。

**(d)** 取 $\beta$ 各坐标均大于所有 $\alpha_i$ 的相应坐标。对各 $g_i$ 从坐标原点作 $\beta_j-\alpha_{ij}$ 次坐标积分，得到连续且多项式增长的函数 $G_i$，满足 $\partial^{\beta-\alpha_i}G_i=g_i$。连续性也可由紧盒上有界的输入与连续变化的积分区间和幂次核得到。于是 $f=\partial^\beta\sum_iG_i$。题设逆向不成立：$f(x)=x_1$ 本身为增长温和的连续函数，但对固定单位积分测试函数的平移，$f$ 的配对可无界，而 (c) 中任一分布的这种配对一致有界。

**(e)** 此处须将任意分布改为缓增分布。否则例如 $f(x)=e^{x_1}$ 乘任意 $\rho^{-m}$ 后，沿正 $x_1$ 平移测试仍具有指数增长，因而不可能属于 (c) 的类。若 $f$ 缓增，其配对由有限个 $\sup_x\rho(x)^r|\partial^\alpha\varphi(x)|$ 控制。取 $m\ge r$，对 $\rho^{-m}\varphi$ 作 Leibniz 展开，此半范数由有限个 $\|\partial^\gamma\varphi\|_\infty$ 控制。对测试函数，这些再由 (a) 的 $L^1$ 导数估计控制。故 $\rho^{-m}f$ 连续延拓到 $\mathcal D_{L^1}$（利用 (b) 的稠密性）。

**(f)** 若 $f$ 缓增，由 (e, c) 写 $f=\sum_i\rho^m\partial^{\alpha_i}g_i$。反复用乘积法则把每一项化为有限个形如 $\partial^\gamma(h g_i)$ 的项，其中 $h$ 是 $\rho^m$ 的某阶导数，至多多项式增长。再像 (d) 一样取共同的更高多重指标并逐坐标积分，得到 $f=\partial^\beta G$，其中 $G$ 连续、多项式增长。写 $G=\rho^M g$，对足够大的整数 $M$，$g$ 连续有界。反向，$\rho^M g$ 是多项式增长的局部可积函数，给出缓增分布，且分布微分保持缓增性。

---
