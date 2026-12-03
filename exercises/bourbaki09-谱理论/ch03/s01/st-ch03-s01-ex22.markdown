## 题面

仅在习题 1 至 5 中，K 表示一个完备的非阿基米德、非离散的赋值域，其赋值记为 $x \mapsto |x|$ 。我们还用 $\mathrm{G} \subset \mathbf{R}_{+}^{*}$ 表示 $\mathrm{K}^{*}$ 在映射 $x \mapsto |x|$ 下的像。所考虑的巴拿赫空间都是 $\mathrm{K}$ 上的巴拿赫空间。

我们保留上一习题的记号。设 R 是从 $\mathrm{H}^{2}(\mathbf{T})$ 到 $\mathrm{L}^{2}(\mathbf{T})$ 的由 $\mathrm{R}f(\theta)=f(-\theta)$ 定义的连续线性映射。对 $g\in\mathrm{L}^{\infty}(\mathbf{T})$，我们令 $\Gamma_{g}=\mathrm{PM}_{g}\mathrm{R}$ 。

**a)** 证明线性映射 $\Gamma\colon g\mapsto\Gamma_{g}$ 是从 $\mathrm{L}^{\infty}(\mathbf{T})$ 到 $\mathcal{L}(\mathrm{H}^{2}(\mathbf{T}))$ 的连续映射，范数 $\leqslant 1$，且其核 F 等于 $\mathrm{H}^{2}(\mathbf{T})^{\circ}\cap\mathrm{L}^{\infty}(\mathbf{T})$ 。

**b)** 若 $g$ 是连续函数，则 $\Gamma_g$ 是 $\mathrm{H}^2 (\mathbf{T})$ 的一个紧自同态。

**c)** 设 $g \in \mathrm{L}^{\infty}(\mathbf{T})$ 。我们用 $\alpha_{g}$ 表示 $\mathrm{H}^{2}(\mathbf{T})$ 上由下式定义的线性形式

$$
\alpha_ {g} (f) = \int_ {\mathbf {T}} \Gamma_ {g} (f) (\theta) d \theta .
$$

设 $\mathcal{A}$ 是在 $j$ 下 $\mathrm{H}^2 (\mathrm{D})$ 中由可解析延拓到 $\overline{\mathrm{D}}$ 的一个邻域的全纯函数组成的子空间的像。证明若 $f_{1}$ 和 $f_{2}$ 属于 $\mathcal{A}$ ，则

$$
\alpha_ {g} (f _ {1} f _ {2}) = \int_ {\mathbf {T}} \Gamma_ {g} (f _ {1}) (\theta) f _ {2} (- \theta) d \theta .
$$

$d)$ 设 $\varphi$ 是 $\overline{\mathrm{D}}$ 的一个邻域上的全纯函数，在 $\partial\mathrm{D}$ 上不为零，并设 $f = j(\varphi|\mathrm{D})$ 。则存在 $f_{1}$ 和 $f_{2}$（都在 $\mathscr{A}$ 中），使得 $f = f_{1}f_{2}$，且

$$
\| f \| _ {\mathrm{L} ^ {1} (\mathbf {T})} = \| f _ {1} \| _ {\mathrm{L} ^ {2} (\mathbf {T})} \| f _ {2} \| _ {\mathrm{L} ^ {2} (\mathbf {T})}.
$$

（设 $z_{1},\ldots,z_{n}$ 是 $\varphi$ 在 D 中的零点；则存在一个在 D 的邻域内全纯的函数 $\psi$，使得

$$
\varphi (z) = \prod_ {k = 1} ^ {n} \frac {z - z _ {k}}{1 - \overline {{z}} _ {k} z} \psi (z) ^ {2}
$$

对所有 z 成立。）

**e)** 证明对所有 $f \in \mathrm{H}^{2}(\mathbf{T})$ ，我们有不等式

$$
\left| \alpha_ {g} (f) \right| \leqslant \left\| \Gamma_ {g} \right\| _ {\mathscr {L} \left(\mathrm{H} ^ {2} (\mathbf {T})\right)} \| f \| _ {\mathrm{L} ^ {1} (\mathbf {T})}.
$$

（若 $\varphi \in \mathrm{H}^2 (\mathrm{D})$ ，则存在 ]0,1[ 中的一个序列 $(r_n)_{n\in \mathbf{N}}$，使得对每个 $n\in \mathbf{N}$ ，函数 $\varphi_{n}$（由 $\varphi_{n}(z) = \varphi (r_{n}z)$ 定义）在 $\partial \mathrm{D}$ 上没有零点，且 $\lim \varphi_n = \varphi$ 在 $\mathrm{H}^2 (\mathrm{D}).$ 中

由此推出存在 $h \in \mathrm{L}^{\infty}(\mathbf{T})$，使得

$$
\alpha_ {g} (f) = \int_ {\mathbf {T}} f (\theta) h (\theta) d \theta
$$

对所有 $f \in \mathrm{H}^2(\mathbf{T})$ 成立，且 $\|h\|_{\mathrm{L}^\infty(\mathbf{T})} \leqslant \| \Gamma_g \|_{\mathcal{L}(\mathrm{H}^2(\mathbf{T}))}$ 。

$f)$ 证明存在 $k \in \mathrm{L}^{\infty}(\mathbf{T})$，使得 $\Gamma_g = \Gamma_k$ 且 $\| k \|_{\mathrm{L}^{\infty}(\mathbf{T})} = \| \Gamma_g \|_{\mathcal{L}(\mathrm{H}^2(\mathbf{T}))}$ 。

于是映射 $\widehat{\Gamma}\colon\mathrm{L}^{\infty}(\mathbf{T})/\mathrm{F}\to\mathcal{L}(\mathrm{H}^{2}(\mathbf{T}))$ 是一个等距（“内哈里定理”）。

$g)$ 设 $g$ 是 $\mathbf{T}$ 上的连续函数。则我们有 $d(g, \mathrm{F}) = d(g, \mathrm{F} \cap \mathcal{C}(\mathbf{T}))$ 。（对 $\mathrm{R} > 1$ ，用下式定义线性映射 $\mathrm{P}_{\mathrm{R}}$，即从 $\mathrm{L}^{\infty}(\mathbf{T})$ 到 $\mathcal{C}(\mathbf{T})$ 的映射：

$$
\mathrm{P} _ {\mathrm{R}} f (\theta) = \int_ {\mathbf {T}} \frac {\mathrm{R} ^ {2} - 1}{| \mathrm{R} e ^ {i (\theta - \varphi)} - 1 | ^ {2}} f (\varphi) d \varphi .
$$

则有 $\| \mathrm{P}_{\mathrm{R}}f\|_{\mathcal{C}(\mathbf{T})}\leqslant \| f\|_{\mathrm{L}^{\infty}(\mathbf{T})}$，且若 $f\in \mathcal{C}(\mathbf{T})$ ，则 $\mathrm{P_R}f\to f$ 在 $\mathcal{C}(\mathbf{T})$ 中成立（当 $\mathrm{R}\rightarrow 1.$）。

由此推出 $\Gamma(\mathcal{C}(\mathbf{T}))$ 是 $\mathcal{L}(\mathrm{H}^{2}(\mathbf{T}))$ 的一个闭子空间（“萨拉森定理”）。

**h)** 设 $g \in \mathrm{L}^{\infty}(\mathbf{T})$ 满足 $\Gamma_{g}$ 是一个紧自同态。对 $m \in Z$，我们令 $e_{m}(\theta) = e^{im\theta}$ 。证明 $\|\Gamma_{ge_{-m}}\|_{\mathcal{L}(\mathrm{H}^{2}(\mathbf{T}))}$ 当 m 趋于 $+\infty$ 时趋于零，然后证明存在 F 中的一个序列 $(h_{m})_{m \in \mathbf{N}}$，使得序列 $(e_{m}h_{m})_{m \in \mathbf{N}}$ 在 $\mathrm{L}^{\infty}(\mathbf{T})$ 中收敛于 g。由此推出在 g 模 F 的类中存在一个连续函数（“哈特曼定理”）。

## 解答

写 $e_j(\theta)=e^{ij\theta}$，$\widehat g(k)=\int_{\mathbf T}g(\theta)e^{-ik\theta}\,d\theta$。

**a)** $\|P\|=\|R\|=1$，故 $\|\Gamma_g\|\le\|g\|_\infty$，映射线性。对 $i,j\ge0$ 有
$$
\langle e_i,\Gamma_g e_j\rangle=\widehat g(i+j).
$$
因此核 $F$ 恰由所有非负 Fourier 系数为零的函数组成，即 $H^2(\mathbf T)^\perp\cap L^\infty(\mathbf T)$。

**b)** 若 $g$ 是三角多项式，上述矩阵只在有限个 $i+j$ 上非零，故有限秩。一般连续 $g$ 由一致逼近及 a) 得紧。

**c)** $f_2(-\theta)$ 只有非正频率，故在双线性积分配对 $\int h(\theta)f_2(-\theta)d\theta$ 中，$h$ 可用 $Ph$ 代替（先用三角多项式，再按 $L^2$ 逼近）。此外 $\int Ph=\int h$。所以
$$
\alpha_g(f_1f_2)=\int g(\theta)f_1(-\theta)f_2(-\theta)\,d\theta
=\int\Gamma_g(f_1)(\theta) f_2(-\theta)\,d\theta.
$$

**d)** 将 $\varphi$ 在圆盘内的零点按重数列出，取有限 Blaschke 乘积 $B(z)=\prod_j(z-z_j)/(1-\bar z_j z)$。$\varphi/B$ 全纯无零于一个包含闭圆盘的稍大圆盘，故可取全纯平方根 $\psi$。于是 $\varphi=(B\psi)\psi$，且在圆周上 $|B|=1$。取两个因子的边界函数 $f_1,f_2$，它们属 $\mathcal A$，且 $\|f\|_1=\|\psi\|_2^2=\|f_1\|_2\|f_2\|_2$。

**e)** 对 d) 的 $f$，由 c) 和 Cauchy–Schwarz，
$$
|\alpha_g(f)|\le\|\Gamma_g\|\|f_1\|_2\|f_2\|_2=\|\Gamma_g\|\|f\|_1.
$$
对一般非零 $\varphi\in H^2(D)$，选 $r_n\uparrow1$ 避开其零点的可数半径，使 $\varphi(r_nz)$ 可用 d)。由 Taylor 系数知这列在 $H^2$ 中趋于 $\varphi$，从而在边界也按 $L^1$ 收敛，且 $\alpha_g$ 按 $L^2$ 连续，故取极限得估计。零函数也满足。Hahn–Banach 将此泛函按 $L^1$ 范数延拓到全空间，并由 $L^1$ 对偶表示得到所称 $h$ 及范数界。

**f)** 令 $k(\theta)=h(-\theta)$，则 $\alpha_k(f)=\int k(\theta)f(-\theta)d\theta=\alpha_g(f)$。取 $f=e_j$ 可知 $k,g$ 的所有非负 Fourier 系数相同，由 a) 得 $\Gamma_k=\Gamma_g$。于是 $\|\Gamma_g\|\le\|k\|_\infty\le\|\Gamma_g\|$，取得等号。对所有代表取范数下确界即得商空间等距。

**g)** 题中的 $P_R$ 是半径 $1/R$ 的 Poisson 卷积，核非负且积分为 $1$，故压缩 $L^\infty$ 范数。Poisson 核在任意固定原点邻域外的积分趋零，由一致连续性得 $P_Rg\to g$ 一致。$P_R$ 对第 $k$ 个 Fourier 系数乘 $R^{-|k|}$，故 $P_R(F)\subset F\cap C(\mathbf T)$。对 $q\in F$，
$$
\|g-P_Rq\|_\infty\le\|g-P_Rg\|_\infty+\|g-q\|_\infty.
$$
取极限及下确界即得两个距离相等。由 f)，$C(\mathbf T)/(F\cap C(\mathbf T))$ 以商范数等距于 $\Gamma(C(\mathbf T))$；前者完备，故像闭。

**h)** 令 $S$ 为 $H^2$ 上的移位 $Se_j=e_{j+1}$。由矩阵元，$\Gamma_{ge_{-m}}=\Gamma_g S^m$。$(S^*)^m$ 强趋零且范数一致有界，所以在紧集 $\overline{\Gamma_g^*(B_{H^2})}$ 上一致趋零，得到 $\|\Gamma_{ge_{-m}}\|\to0$。由 f)，取 $h_m\in F$ 使 $\|ge_{-m}-h_m\|_\infty=\|\Gamma_{ge_{-m}}\|$，乘 $e_m$ 即得 $e_m h_m\to g$。因 $h_m$ 只有严格负频率，$e_m h_m$ 的非负频率仅可能在 $0,\ldots,m-1$。去掉这有限个频率组成的三角多项式后余项属 $F$，故 $\Gamma_{e_m h_m}\in\Gamma(C(\mathbf T))$。它们按算子范数收敛至 $\Gamma_g$，再由 g) 的闭性，得到连续函数代表。

---
