## 题面

设 $n \in \mathbf{N}$ 。我们用 $\mu_n$ 表示 $\mathbf{R}^n$ 上的勒贝格测度。

**a)** 设 $\mathcal{H}_1$ 是映射 $\partial_1\colon \mathcal{D}(\mathbf{R}^n)\to \mathcal{D}(\mathbf{R}^n)$ 的像；它是满足如下条件的 $\varphi \in \mathcal{D}(\mathbf{R}^n)$ 所成的空间：

$$
\int_ {\mathbf {R}} \varphi (x, y) d \mu_ {1} (x) = 0
$$

对所有 $y \in \mathbf{R}^{n-1}$ 成立。

**b)** 设 $\varphi_0\in \mathcal{D}(\mathbf{R})$ 使其在 $\mathbf{R}$ 上的积分等于 1。对每个 $\varphi \in \mathcal{D}(\mathbf{R}^n)$ ，存在 $\varphi_{1}\in \mathcal{H}_{1}$ 使得

$$
\varphi (x, y) = \varphi_ {1} (x, y) + \varphi_ {0} (x) \int_ {\mathbf {R}} \varphi (t, y) d \mu_ {1} (t)
$$

对所有 $(x,y)\in \mathbf{R}\times \mathbf{R}^{n - 1}$ 成立。

**c)** 对每个广义函数 $f \in \mathcal{D}'(\mathbf{R}^{n})$ ，存在 $g \in \mathcal{D}'(\mathbf{R}^{n})$ 使得 $\partial_{1}g = f$ 。若 $g_{1}$ 与 $g_{2}$ 属于 $\mathcal{D}'(\mathbf{R}^{n})$ 且满足 $\partial_{1}g_{1} = \partial_{1}g_{2} = f$ ，则存在广义函数 $h \in \mathcal{D}'(\mathbf{R}^{n-1})$ 使得

$$
\langle g _ {1} - g _ {2}, \varphi \rangle = \langle h, \psi \rangle
$$

对所有 $\varphi\in\mathcal{D}(\mathbf{R}^{n})$ 成立，其中 $\psi\in\mathcal{D}(\mathbf{R}^{n-1})$ 由下式定义：

$$
\psi (y) = \int_ {\mathbf {R}} \varphi (t, y) d \mu_ {1} (t).
$$

$d)$ 设 U 是 $\mathbf{R}^{n}$ 的连通开子集。设 $f \in \mathcal{D}'(\mathrm{U})$ 是满足 $\partial_{i}f = 0$ （对 $1 \leqslant i \leqslant n$ ）的广义函数。广义函数 $f$ 是与一个常值函数相伴的广义函数。

## 解答

设 $n\ge1$，定义 $J\varphi(y)=\int_{\mathbb R}\varphi(t,y)\,dt$。

**(a)** $\partial_1$ 的像包含在 $\ker J$ 内，因为紧支撑原函数在两端为零。若 $J\varphi=0$，令 $P\varphi(x,y)=\int_{-\infty}^x\varphi(t,y)\,dt$。此函数光滑，且在 $x$ 超出 $\varphi$ 的支撑之后再次为零，$y$ 也在原支撑投影外为零。故 $P\varphi\in\mathcal D(\mathbb R^n)$，且 $\partial_1P\varphi=\varphi$。

**(b)** 取 $\varphi_1=\varphi-\varphi_0\otimes J\varphi$。其 $J$ 值为零，因为 $\int\varphi_0=1$，由 (a) 即得。

**(c)** $L\varphi=P(\varphi-\varphi_0\otimes J\varphi)$ 是测试函数到测试函数的连续映射。确切地，在任一固定的紧支撑集合上，输出支撑仍落在固定紧集内，从积分式可用有限多个输入的导数上界控制每个输出的导数上界。令 $\langle g,\varphi\rangle=-\langle f,L\varphi\rangle$。对测试函数 $\varphi$ 有 $L\partial_1\varphi=\varphi$，因此 $\langle\partial_1g,\varphi\rangle=-\langle g,\partial_1\varphi\rangle=\langle f,\varphi\rangle$。若 $w=g_1-g_2$，则 $\partial_1w=0$，所以 $w$ 消去 $\operatorname{im}\partial_1=\ker J$。定义 $\langle h,\psi\rangle=\langle w,\varphi_0\otimes\psi\rangle$，由张量测试函数映射的连续性，$h$ 是分布。利用 (b) 即得 $\langle w,\varphi\rangle=\langle h,J\varphi\rangle$。

**(d)** 取任一闭包紧含于 $U$ 的开球 $B$。用积分为一的光滑近似恒等核 $\rho_\varepsilon$，在 $B$ 上定义 $f_\varepsilon=f*\rho_\varepsilon$，其中 $\varepsilon$ 比 $B$ 到边界的距离小。把卷积按测试函数配对来定义，则可微分，且 $\partial_i f_\varepsilon=(\partial_i f)*\rho_\varepsilon=0$，所以 $f_\varepsilon$ 在 $B$ 为常数。对 $B$ 内测试函数配对，卷积收敛到 $f|_B$，因为测试函数与反射核的卷积在测试函数拓扑里趋于它本身。先用积分为一的测试函数可见这些常数收敛，再对任一测试函数取极限，得 $f|_B$ 为常数分布。有重叠的球的常数相同，由 $U$ 连通，得到全局一个常数。

---
