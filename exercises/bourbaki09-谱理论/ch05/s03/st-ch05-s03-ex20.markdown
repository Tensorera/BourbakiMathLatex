## 题面

设 G 为局部紧群，$\mu$ 为 G 上的左哈尔测度。我们用 $\Delta$ 表示 G 的模。对 G 上的任意函数 f，我们将记 $\widetilde{f} = \Delta f^{*}$ 。

G 上的测度 $\nu$ 称为正定型的，如果 $\langle \nu, \tilde{f} * f \rangle \geqslant 0$ 对每个函数 $f \in \mathcal{K}(\mathrm{G})$ 成立。G 上的局部可积函数 $\varphi$ 称为正定型的，如果 $\langle \varphi, f^* * f \rangle \geqslant 0$ 对每个函数 $f \in \mathcal{K}(\mathrm{G})$ 成立。

**a)** 假设 $\nu$ 有界。测度 $\nu$ 是正定型的，当且仅当 $\gamma(\nu) \geqslant 0$ 。

**b)** 设 $\varphi\in\mathcal{K}(\mathrm{G})$ 。函数 $\varphi$ 作为局部可积函数是正定型的，当且仅当它按照 V, p. 442 的定义 4 是正定型的。

**c)** 设 $\nu$ 为 G 上的一个正定型测度。公式

$$
(f \mid g) _ {\nu} = \langle \nu , \widetilde {f} * g \rangle
$$

在 $\mathcal{K}(\mathrm{G})$ 上定义了一个正埃尔米特型。我们用 $\mathrm{E}_{\nu}$ 表示赋予了该埃尔米特型的 $\mathcal{K}(\mathrm{G})$ 的分离完备希尔伯特空间。

**d)** 对 $f \in \mathcal{K}(\mathrm{G})$ ，函数 $\sigma(g)f \colon g \mapsto (\varepsilon_g * f)\Delta^{1/2}$ 属于 $\mathcal{K}(\mathrm{G})$ ，且 $\| \sigma(g)f \|_{\nu} = \|f\|_{\nu}$ 。映射 $g \mapsto \sigma(g)$ 延拓为 G 在 $\mathrm{E}_{\nu}$ 中的一个酉表示。

**e)** 设 U 为 G 中 e 的开邻域，$\nu$ 为 G 上的正定型测度，使得存在实数 $c \geqslant 0$ 满足

$$
\langle \nu , f * \widetilde {f} \rangle \leqslant c \left(\int_ {\mathrm{G}} f d \mu\right) ^ {2}
$$

其中 $f \in \mathcal{K}(\mathrm{G})$ 为正的且在 U 外为零。存在 G 上的连续正定型函数 $\varphi$ ，使得 $\nu = \varphi \Delta^{-1/2} \cdot \mu$ 。（设 $j$ 为从 $\mathcal{K}(\mathrm{G})$ 到 $\mathrm{E}_{\nu}$ 的典范态射；若 $\mathfrak{B}$ 是 $e$ 的邻域滤子的一组基（其元素都含于 U），而 $f_{\mathrm{V}} \in \mathcal{K}_{+}(\mathrm{G})$ 是支集含于 $V \in B$ 、积分为 1 的函数，证明 $j(f_{\mathrm{V}})$ 沿 B 狭收敛于元素 $y_{0}$ （属于 $E_{\nu}$ ），使得

$$
(j (f) \mid y _ {0}) = \int_ {\mathrm{G}} f ^ {*} d \mu
$$

对 $f \in \mathcal{K}(\mathrm{G})$ 成立；令 $\varphi(g) = (y_0 \mid \sigma(g)y_0)$ ，验证 $\varphi$ 具有所需的性质。

**f)** 设 $\varphi_{1}$ 为 G 上的连续正定函数，$\varphi_{2}$ 为局部可积的正定型函数。若 $\varphi_{1}-\varphi_{2}$ 是正定型的，则 $\varphi_{2}$ 局部几乎处处等于一个连续的正定型函数。（验证可以应用上一问题。）

## 解答

采用内积对第二变量线性的约定。书中 $f^*(x)=\Delta(x)^{-1}\overline{f(x^{-1})}$，故 $\widetilde f(x)=\overline{f(x^{-1})}$。写 $\lambda$ 为左正则表示。

**(a)** 设 $f^\vee(x)=f(x^{-1})$。卷积的定义直接给出
$$
\langle f^\vee,\lambda(s)f^\vee\rangle
=\int_G\overline{f(x^{-1})}f(x^{-1}s)\,d\mu(x)
=(\widetilde f*f)(s).
$$
对于有界 $\nu$，积分表示 $\gamma(\nu)=\int\lambda(s)\,d\nu(s)$ 是有界算子。上式对所有 $f\in\mathcal K(G)$ 积分，利用 $f^\vee$ 也遍历稠密子空间 $\mathcal K(G)$，得到所求等价。

**(b)** Haar 测度的反演换元给
$$
\int_G\varphi(s)(f^**f)(s)\,d\mu(s)
=\int_{G\times G}\overline{f(x)}f(y)\varphi(x^{-1}y)\,d\mu(x)d\mu(y).
$$
若 $\varphi$ 连续正定，可用其循环表示将右边写成 $\|\int f(y)\pi(y)v\,d\mu(y)\|^2$。反过来，把 $f$ 换成 $\sum_j a_j\lambda(x_j)\eta_V$，其中 $\eta_V\ge0$、积分为一且支集趋于 $e$。连续性使双积分趋于 $\sum_{ij}\bar a_i a_j\varphi(x_i^{-1}x_j)$，故此和非负。这个论证也适用于不具紧支集的连续 $\varphi$，因为每次涉及的积分均在紧集上。

**(c)** 该式是半双线性的，其二次型按定义为非负实值。极化恒等式给 Hermite 对称性，并给 Cauchy–Schwarz 不等式，故可以对零范数子空间取商再完备化。

**(d)** 令 $\omega=\Delta^{1/2}\nu$，并令 $F=\Delta^{-1/2}f$、$H=\Delta^{-1/2}h$。由 $\Delta$ 的乘法性，
$$
\widetilde f*h=\Delta^{1/2}(F^**H), \qquad
\langle j(f),j(h)\rangle=\omega(F^**H).
$$
在右边的模型中，$F\mapsto\lambda(s)F$ 是等距的，因为
$(\lambda(s)F)^**(\lambda(s)H)=F^**H$，这也可从 $\varepsilon_s^*=\varepsilon_{s^{-1}}$ 看出。左平移在测试函数拓扑下连续，且该半范数对测试函数拓扑连续，故所得酉表示强连续。换回 $f$ 得
$$
\sigma(s)f=\Delta(s)^{1/2}(\varepsilon_s*f).
$$
这里模因子在群参数 $s$ 处取值。若将题面右式理解成乘自变量上的函数 $\Delta^{1/2}$，则在 $s=e$ 时通常已不是恒等映射。

**(e)** 取题给的 $f_V$。在充分小的 $V$ 上，$\widetilde f_V$ 支于 $U$，且积分有一致上界，由反演换元和 $\Delta$ 在 $e$ 处连续可知。因此对 $\widetilde f_V$ 用假设，得到 $\|j(f_V)\|^2\le C$。设 $\eta_V=\Delta^{-1/2}f_V$。它们的积分趋于一，支集趋于 $e$，故构成双侧近似恒等，在固定测试函数的卷积下按测试函数拓扑逼近。以 $J(F)=j(\Delta^{1/2}F)$ 记上问模型的典范映射，则
$$
\langle J(F),J(\eta_V)\rangle
=\omega(F^**\eta_V)\longrightarrow\omega(F^*).
$$
有界性和 $J(\mathcal K(G))$ 稠密说明 $J(\eta_V)=j(f_V)$ 弱收敛到唯一的 $y_0$，且 $\langle j(f),y_0\rangle=\nu(\widetilde f)$。题面的 $\int f^*\,d\mu$ 须换成此式，例如 $\nu=0$ 时原右式就不能成立。

记上问表示的积分形式为 $\sigma(F)$。因
$\sigma(F)J(\eta_V)=J(F*\eta_V)\to J(F)$，取弱极限可知 $\sigma(F)y_0=J(F)$。同样 $\sigma(F^*)y_0=J(F^*)$，从伴随关系得到
$$
\omega(F)=\langle J(F^*),y_0\rangle
=\langle y_0,\sigma(F)y_0\rangle.
$$
令 $\varphi(s)=\langle y_0,\sigma(s)y_0\rangle$，它连续正定，故上式说明 $\omega=\varphi\mu$，亦即 $\nu=\varphi\Delta^{-1/2}\mu$。

**(f)** 取 $\nu=\varphi_2\Delta^{-1/2}\mu$。由 (d) 的恒等式和假设，$\nu$ 为正定型。对正的 $f$ 令 $F=\Delta^{-1/2}f$，则
$$
\nu(f*\widetilde f)=\int \varphi_2(F*F^*)\,d\mu
\le \int \varphi_1(F*F^*)\,d\mu
\le \varphi_1(e)\|F\|_1^2.
$$
末步来自 $\varphi_1$ 的循环表示和 $\|\sigma(F)\|\le\|F\|_1$。在相对紧的单位邻域上 $\|F\|_1\le C\int f$，故 (e) 适用，所得连续正定函数与 $\varphi_2$ 局部几乎处处相等。

---
