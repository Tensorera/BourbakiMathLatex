## 题面

在本节习题中，除非另有说明，G 表示赋有左哈尔测度的局部紧拓扑群，该测度记为 $\mu$。

假设 G 是局部紧单模群。令 Γ 为 G 的离散子群，使商空间 X = Γ\\ G 是紧的。令 μ 为 G 上的哈尔测度，β 为 Γ 上的计数测度；记 $\widetilde{\mu} = \mu/\beta$。

令 $\varrho$ 为 V, 第 404 页例 3 中定义的 G 在 $\mathrm{L}^{2}(\mathrm{X},\widetilde{\mu})$ 上的酉表示。

对于 $\gamma\in\Gamma$，记 $\Gamma_{\gamma}$（分别为 $\mathbf{G}_{\gamma}$）为 $\gamma$ 在 $\Gamma$（分别在 $\mathbf{G}$）中的中心化子。$a)$ 群 $\mathbf{G}_{\gamma}$ 是单模的。

**b)** 令 $\varphi\in\mathcal{K}(\mathrm{G})$。对于每个 $\Gamma$-自守酉表示 $\pi$，自同态 $\pi(\varphi)$ 都有有限迹。

**c)** 有

$$
\operatorname{Tr} (\varrho (\varphi)) = \sum_ {\pi \in \widehat {\mathrm{G}}} m _ {\pi} (\varrho) \operatorname{Tr} (\pi (\varphi))
$$

其中 $m_{\pi}(\varrho)$ 是 $\pi$ 在 $\varrho$ 中的重数（“迹公式的谱侧”）。

**d)** 令 $\Gamma^{\sharp}$ 为 $\Gamma$ 的共轭类集。对于 $\gamma \in \Gamma^{\sharp}$，记 $\beta_{\gamma}$ 为 $\Gamma_{\gamma}$ 上的计数测度。有

$$
\mathrm{Tr} (\varrho (\varphi)) = \sum_ {\gamma \in \Gamma^ {\sharp}} \int_ {\Gamma_ {\gamma} \backslash G} \varphi (x ^ {- 1} \gamma x) d (\mu / \beta_ {\gamma}) (x).
$$

**e)** 固定 $\mu_{\gamma}$ 在 $G_{\gamma}$ 上的哈尔测度，对所有 $\gamma \in \Gamma$。有

$$
\operatorname{Tr} (\varrho (\varphi)) = \sum_ {\gamma \in \Gamma^ {\sharp}} \int_ {G _ {\gamma} \backslash G} \int_ {\Gamma_ {\gamma} \backslash G _ {\gamma}} \varphi (x ^ {- 1} y ^ {- 1} \gamma y x) d (\mu_ {\gamma} / \beta_ {\gamma}) (y) d (\mu / \mu_ {\gamma}) (x).
$$

$f)$ 对每个 $\gamma \in \Gamma$，测度 $\mu_{\gamma} / \beta_{\gamma}$ 在 $\Gamma_{\gamma} \backslash G_{\gamma}$ 上是有限的。$g)$ 有

$$
\mathrm{Tr} (\varrho (\varphi)) = \sum_ {\gamma \in \Gamma^ {\sharp}} (\mu_ {\gamma} / \beta_ {\gamma}) (\Gamma_ {\gamma} \backslash \mathrm{G} _ {\gamma}) \int_ {\mathrm{G} _ {\gamma} \backslash \mathrm{G}} \varphi (x ^ {- 1} \gamma x) d (\mu / \mu_ {\gamma}) (x)
$$

（“迹公式的几何侧”；将此表达式与 c) 中所得表达式相等联系起来的公式，称为 Γ-自守表示的“迹公式”。）

**h)** 置 G = R 且 $\Gamma = Z$。验证此时迹公式等价于泊松公式（参见 II, 第 239 页）。

## 解答

首先，题列等式在适当的迹类测试函数上成立，但 $\varphi\in\mathcal K(G)=C_c(G)$ 本身不足以保证 (b)、(c) 所用的迹存在。以下证明几何侧、给出完整迹公式的一个测试函数类，并说明字面假设下的问题。

**(a)、(f)** 由商空间紧，取紧集 $K\subset G$ 使 $G=\Gamma K$。若 $z\in G_\gamma$ 写为 $z=\delta k$，则
$$
\delta^{-1}\gamma\delta=k\gamma k^{-1}\in\Gamma\cap K\gamma K^{-1}.
$$
因离散子群闭，这个集合有限。对每个在此出现的值 $\eta$，固定一个 $\delta_\eta\in\Gamma$ 满足 $\delta_\eta^{-1}\gamma\delta_\eta=\eta$。于是 $\delta\delta_\eta^{-1}\in\Gamma_\gamma$，所以 $z$ 属于 $\Gamma_\gamma \delta_\eta K$，且相应的 $\delta_\eta k$ 在 $G_\gamma$ 中。这证明 $\Gamma_\gamma\backslash G_\gamma$ 由有限个紧集的像覆盖，因而紧。

一般而言，若局部紧群 $J$ 有余紧离散子群 $D$，则 $J$ 单模：左 Haar 测度在 $D$ 的左平移下不变，借助小到互不交平移的局部截面下降为 $D\backslash J$ 上的测度。该测度非零且因商紧而有限。右平移的模因子与左 Haar 测度相同，而右平移保持商的总质量，所以因子恒为 $1$。应用于 $J=G_\gamma,D=\Gamma_\gamma$，得到单模性和所需有限体积。

**(b)、(c)** 对 $\varphi\in C_c(G)$，积分算子的核为
$$
K_\varphi(\dot x,\dot y)=\sum_{\delta\in\Gamma}\varphi(x^{-1}\delta y).
$$
它是连续函数，因为在任意紧的 $x,y$ 范围内，能出现的 $\delta$ 属于有限集；表达式与代表的选取无关。由 Haar 测度的商积分及换元，此核给出 $\varrho(\varphi)$。故 $\varrho(\varphi)$ 及其在不可约自守子表示上的限制都是 Hilbert–Schmidt 算子。

若进一步取 $\varphi$ 为有限多个 $\alpha*\eta$ 的和（$\alpha,\eta\in C_c(G)$），则 $\varrho(\alpha*\eta)=\varrho(\alpha)\varrho(\eta)$，是两个 Hilbert–Schmidt 算子的积，所以迹类。相同论证适用于不可约自守块。由该正则表示的不可约直和分解，其迹就是各块迹的和，每个不可约类按重数重复；迹范数可和确保迹之和绝对收敛。这证明该测试函数类上的 (b)、(c)。同一类上，还有
$$
\operatorname{Tr}\varrho(\varphi)
=\int_{\Gamma\backslash G} K_\varphi(\dot x,\dot x)\,d\widetilde\mu(\dot x).
$$
对单个卷积，两 Hilbert–Schmidt 算子积的迹为 $\int K_\alpha(x,y)K_\eta(y,x)\,d\widetilde\mu(x)d\widetilde\mu(y)$（由 Hilbert–Schmidt 内积公式）。积的核是对中间变量积分的连续核，与 $K_{\alpha*\eta}$ 相等，故上式成立，再取线性组合。

**(d)** 对角积分对所有连续紧支撑 $\varphi$ 都有意义。取 $x\in K$ 时，只可能有 $\delta\in\Gamma\cap K\operatorname{supp}(\varphi)K^{-1}$，所以绝对可积。将 $\sum_{\delta\in\Gamma}$ 按共轭类拆开。固定代表 $\gamma$ 后，该类的一项由 $\delta^{-1}\gamma\delta$ 给出，其中 $\delta\in\Gamma_\gamma\backslash\Gamma$。商积分公式展开这组求和：
$$
\int_{\Gamma\backslash G}\sum_{\delta\in\Gamma_\gamma\backslash\Gamma}
\varphi(x^{-1}\delta^{-1}\gamma\delta x)\,d\widetilde\mu(\dot x)
=\int_{\Gamma_\gamma\backslash G}\varphi(x^{-1}\gamma x)\,d(\mu/\beta_\gamma)(x).
$$
因此在上面迹类测试函数上，这给出 (d)；在一般 $C_c$ 上，左端应理解为对角积分。

**(e)、(g)** 对 $\Gamma_\gamma\backslash G\to G_\gamma\backslash G$ 再作一次商积分。由 (a)、(f)，内层有有限 Haar 商体积，且测度的规范化正是 $\mu_\gamma/\beta_\gamma$ 与 $\mu/\mu_\gamma$。这给出 (e)。因为 $y\in G_\gamma$ 时 $y^{-1}\gamma y=\gamma$，内层被积函数与 $y$ 无关，立即得到 (g)。与 (c) 相等便是该测试函数类的迹公式。

**(h)** 对 $G=\mathbb R,\Gamma=\mathbb Z$，几何侧为 $\sum_{m\in\mathbb Z}\varphi(m)$，取通常 Lebesgue 测度时中心化子的商体积为 $1$。在 $\mathbb Z\backslash\mathbb R$ 上的特征标 $e^{2\pi i nx}$ 构成正交基，各重数为 $1$，对应的积分算子特征值为 $\int_{\mathbb R}\varphi(t)e^{2\pi i nt}\,dt$。对光滑紧支撑 $\varphi$，这些数绝对可和，迹公式恰为泊松公式。

**原 $C_c$ 假设的反例。** 先构造一个 Fourier 系数不绝对可和的圆周连续函数。置 $P_0=Q_0=1$，递推
$$
P_{m+1}=P_m+z^{2^m}Q_m,\qquad Q_{m+1}=P_m-z^{2^m}Q_m.
$$
两多项式在次数 $0,\ldots,2^m-1$ 的系数均为 $\pm1$，且在 $|z|=1$ 上有 $|P_m|^2+|Q_m|^2=2^{m+1}$。故
$$
F(z)=\sum_{m\ge1}\frac{2^{-m}}{m} z^{2^m}P_m(z)
$$
一致收敛，而各互不交的频段的 Fourier 系数绝对和为 $1/m$，所以总体不绝对可和。取 $G$ 为圆群、$\Gamma=\{1\}$、$\varphi=F$，则 $\varrho(\varphi)$ 在特征标基上的对角值就是这些 Fourier 系数（至多换符号），因而不迹类，说明一般 (c) 的左端没有所声称的迹。

甚至 (b) 中一个不可约自守表示也能失败。取 Heisenberg 群 $G=\mathbb R^3$，乘法 $(a,b,c)(a',b',c')=(a+a',b+b',c+c'+ab')$，格 $\Gamma=\mathbb Z^3$。商有单位立方体为基本域。表示
$$
(\pi(u,v,w)f)(x)=e^{2\pi i(w+xv)}f(x+u)
$$
由映射
$$
f\longmapsto e^{2\pi ic}\sum_{n\in\mathbb Z}f(a+n)e^{2\pi inb}
$$
等距交织到 $L^2(\Gamma\backslash G)$：在基本域对 $b$ 取 Parseval 得等距，代入群律验证左格不变与右作用。它不可约，因为如果 $g$ 垂直于非零 $f$ 的全部平移和调制，则对每个 $u$，函数 $\bar g(x)f(x+u)$ 的 Fourier 变换处处为零，故它几乎处处为零；再用 Fubini 得 $\|g\|_2^2\|f\|_2^2=0$。

把上面的非绝对可和圆周函数用有限个微小开弧的光滑单位分解切开，至少一片仍非绝对可和，否则求和会给出原函数绝对可和。平移该片，将其记作支撑紧含于 $(-1/2,1/2)$ 的连续函数 $J$，其整数 Fourier 系数仍不绝对可和。选非负偶函数 $k\in C_c(\mathbb R)$，支撑足够靠近零使 $\widehat k(x)>0$ 于 $[0,1]$，再选 $\ell\in C_c(\mathbb R)$ 满足 $\int\ell(w)e^{2\pi iw}\,dw=1$。令
$$
W(u)=\int_{\max(0,-u)}^{\min(1,1-u)}\widehat k(x)\,dx\quad(|u|<1),
\qquad h(u)=J(u)/W(u)
$$
并在 $J$ 的支撑之外将 $h$ 取零。由于 $W$ 在该支撑上严格为正，$h$ 连续紧支撑。对 $\varphi(u,v,w)=h(u)k(v)\ell(w)$，有
$$
(\pi(\varphi)f)(x)=\widehat k(x)\int h(u)f(x+u)\,du .
$$
在正交归一族 $e_j(x)=1_{[0,1]}(x)e^{2\pi ijx}$ 上，其对角元为 $\int h(u)W(u)e^{2\pi iju}\,du=\int J(u)e^{2\pi iju}\,du$，不绝对可和。迹类算子在任何正交归一族上的对角元都绝对可和，故该自守不可约块给出了 (b) 的反例。

---
