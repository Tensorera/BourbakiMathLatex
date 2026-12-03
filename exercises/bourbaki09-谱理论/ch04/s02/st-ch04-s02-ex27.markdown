## 题面

除另有说明外，在本节的各习题中，E 表示一个复希尔伯特空间。

我们打算证明习题 25 问题 $b$ 中论断的逆命题。为此，将利用下面 V, p. 503 习题 23 的结果与记号。特别地，G 表示群 $\mathbf{R}_{+}^{*}$ ，它赋有哈尔测度 $\mu = x^{-1}dx$ ，并与群 $i\mathbf{R}$ 通过映射 $(x, it) \mapsto x^{it}$ 对偶。我们用 X 表示 G 的恒等映射。

我们分别用 co、si 与 ta 表示 iR 上的函数 $it \mapsto \cos(i\pi t)$、$it \mapsto \sin(i\pi t)$ 与 $it \mapsto \tan(i\pi t)$ 。

设 $f \in \text{Loe}(\mathbf{G})$ 满足习题 25 问题 $f$ 的条件 (i)、(ii) 与 (iii)。

**a)** 设 $\alpha$ 是由 $x \mapsto x / (1 + x)$ 给出的 $G$ 上的函数。我们有 $\mathrm{I}_{\alpha} = ] - 1,0[$ ，并且 $\widehat{\alpha}(s) = -\pi / \sin(\pi s)$ 对 $s \in \mathrm{B}_f$ 成立。

**b)** 函数 ta 在 $i\mathbf{R}$ 上有界。我们令 $v = F \circ m_{ta} \circ \overline{F}$ ；它是 $L^{2}(G)$ 的自同态，满足 $\|v\| \leqslant 1$ 且 $\mathcal{R}(v) = 0$ 。

**c)** 设 $\varepsilon > 0$ 是实数。我们用 $u_{\varepsilon}$ 表示由 $h_{\varepsilon} = \mathrm{X}/(1 + \varepsilon\mathrm{X})$ 给出的 $\mathrm{L}^2(\mathrm{G})$ 上的乘法自同态。我们有 $u_{\varepsilon} \geqslant 0$ ，并且对每个 $\varphi \in \mathrm{L}^2(\mathrm{G})$ 以及每个有界连续函数 $f$ （在 $\mathrm{G}$ 上），有

$$
\langle \varphi | \mathcal {R} (f (u _ {\varepsilon}) v) \varphi \rangle = \frac {1}{2} \langle f \circ h _ {\varepsilon} | \mathrm{Q} (\varphi) \rangle
$$

$\mathrm{Q}(\varphi) = \overline{\varphi} v(\varphi) + \overline{v(\varphi)}\varphi .$

**d)** 设 F 是 $\mathrm{L}^{2}(i\mathbf{R})$ 的由诸函数 $t \mapsto e^{\alpha(it - s_{0})^{2}}$ （其中 $\alpha \in R_{+}^{*}$ ，$s_{0} \in C$ ）生成的向量子空间；它在 $\mathrm{L}^{2}(i\mathbf{R})$ 中稠密。

**e)** 设 $\psi \in \mathrm{F}$ 。存在 $\varphi \in \mathrm{L}^2 (\mathbf{G})$ 使得 $\widehat{\varphi} = \mathrm{co}\cdot \psi$。令 $g = \mathrm{Q}(\varphi)$。我们有 $g\in \mathrm{L}^{1}(\mathrm{G})$ ，并且存在 $\mathbf{C}$ 上的全纯函数，它到 $i\mathbf{R}$ 的限制与 $\widehat{g}$ 一致。此外

$$
\widehat {g} = \frac {1}{2 i \pi} (\psi^ {*} * \psi) \mathrm{si}.
$$

$f)$ 对每个 $\varepsilon > 0$ ，我们有 $\mathcal{R}(u_{\varepsilon} \circ v) \geqslant 0$ 。（计算 $\langle \varphi | \mathcal{R}(u_{\varepsilon} u) \varphi \rangle$ ，当 $\varphi$ 是上一问题中那样的函数时；并像 V, p. 503 习题 23 的问题 $d$ 中那样使用 G 上的卷积。）

$g)$ 设 $f \in \mathrm{Loe}(\mathbf{R}_{+}^{*})$。设 $g$ 是与 $\psi \in F$ 如问题 $e)$ 中那样相伴的函数。我们则有

$$
\int_ {\mathrm{G}} f g d \mu \geqslant 0
$$

以及

$$
\int_ {\mathbf {R}} \widehat {f} (- \sigma - i t) \sin (\pi (\sigma + i t)) (\psi^ {*} * \psi) (\sigma + i t) d t \geqslant 0
$$

对所有 $\sigma\in]0,1[$ 成立。

**h)** 设 $\sigma \in ]0,1[$ 。函数 $q$ 由 $q(s) = \widehat{f}(-s)\sin(\pi s)$ （对 $s$ 满足 $\mathcal{R}(s) = \sigma$ ）定义，它满足

$$
\sum_ {i = 0} ^ {n} \sum_ {j = 0} ^ {n} \bar {t} _ {i} t _ {j} q \left(\frac {1}{2} (\bar {z} _ {i} + z _ {j})\right) \geqslant 0
$$

对所有 $n \in N$ 以及所有复数族 $(t_{i})_{0 \leqslant i \leqslant n}$ 与 $(z_{i})_{0 \leqslant i \leqslant n}$ （它们满足对每个 i 有 $\mathcal{R}(z_{i}) = \sigma$ ）成立。

**i)** 存在 G 上的正测度 $\nu_0$ ，使得 $\widehat{\nu}_0(it) = \widehat{f}(-it)\sin(i\pi t)/\pi$ 对所有 $t\in\mathbf{R}$ 成立；我们有 $\mathrm{X}^{\sigma}\in\mathrm{L}^{1}(\mathrm{G},\nu_{0})$ ，若 $0<\sigma<1$ 。

**j)** 设 $\nu = \check{\nu}_0$。测度 $\nu$ 是有界的。（先验证 $]-1,0[ \subset I_{\nu}$ ，再验证 $\widehat{\nu}(-t)$ 当 $t \to 0$ 时有界，以此证明 $\nu([1,+\infty[)$ 有限。）对每个 $x$ ，我们有

$$
f (x) = \int_ {\mathrm{G}} \frac {x}{x + t} d \nu (t).
$$

## 解答

用 $x=e^r$ 将 Haar 测度写成 $dr$。记 Mellin 变换 $\widehat b(s)=\int b(x)x^s\,d\mu(x)$，于是 $s=it$ 处是正号 Fourier 变换，逆变换带 $1/(2\pi)$。本题只需 $f$ 算子单调、$0\le f(x)\le C x/(1+x)$；所给零端导数和两端极限蕴含此界。

a) $\alpha(x)=x/(1+x)$ 在零端与 $x$ 同阶，在无穷端与 1 同阶，故 $I_\alpha=(-1,0)$。该条带上 Beta 积分给出 $\widehat\alpha(s)=\int_0^\infty x^s/(1+x)\,dx=-\pi/\sin(\pi s)$。公式的定义域是 $B_\alpha$。

b) 在正号变换下取乘子 $\mathrm{ta}(it)=i\tanh(\pi t)$。其模至多 1，且值纯虚，故相应算子 $v$ 范数至多 1、$v^*=-v$。这里按 e)、f) 的公式所确定的取向，以先变换、乘以 $\mathrm{ta}$、再反变换定义 $v$。

c) $h_\varepsilon$ 实值、非负且有界。对实值 $f$，直接将 $\langle\varphi,f(u_\varepsilon)v\varphi\rangle$ 与其复共轭平均，就得到题给公式，右侧按 $\int(f\circ h_\varepsilon)Q(\varphi)\,d\mu/2$ 解释。若 $f$ 任取复值，原恒等式须修改，不能直接将 $f$ 提出实部。

d) 已有一个高斯的全部实平移。若 $L^2$ 函数与它们均正交，则它与该高斯的卷积恒零。经 Fourier 变换，高斯变换处处非零，故该函数为零，证明稠密。

e) $\cos(\pi s)\psi(s)$ 在虚轴仍平方可积，故有相应的 $\varphi$。$g=\bar\varphi v\varphi+\overline{v\varphi}\varphi$ 可积。用上标 $*$ 表示 $\psi^*(z)=\overline{\psi(\bar z)}$。两乘积的变换为卷积，将
$$
\cos(\pi(s-z))\sin(\pi z)+\sin(\pi(s-z))\cos(\pi z)=\sin(\pi s)
$$
代入即得 $\widehat g(s)=\sin(\pi s)(\psi^**\psi)(s)/(2\pi i)$，卷积沿向上的虚轴以 $dz$ 积分。两因子都是有限个复平移高斯，各自乘以 $\cos$ 或 $\sin$ 仍是高斯乘有限个指数项。变换回 $r$ 后得到同类函数，所以 $g(e^r)$ 具有高斯衰减，且式子两边全纯延拓到整个平面。卷积线还可平移，由水平边上的高斯衰减及 Cauchy 积分定理。

f) 对 $s=\sigma+it$、$0<\sigma<1$，把 e) 的卷积线移至 $\sigma/2+i\mathbb R$，写 $H(\tau)=\psi(\sigma/2+i\tau)$。此时
$$
\widehat g(\sigma+it)=\frac{\sin(\pi(\sigma+it))}{2\pi}\int_{\mathbb R}\overline{H(\tau-t)}H(\tau)\,d\tau.
$$
又 $h_\varepsilon(x)=\varepsilon^{-1}\alpha(\varepsilon x)$，故 $\widehat h_\varepsilon(-s)\sin(\pi s)=\pi\varepsilon^{s-1}$。对 $x^{-\sigma}h_\varepsilon$ 与 $x^\sigma g$ 用 Fourier 对偶积分公式，得到 $\int h_\varepsilon g\,d\mu$ 是正系数乘
$$
\left|\int_{\mathbb R}\varepsilon^{i\tau}H(\tau)\,d\tau\right|^2.
$$
因此在所构造的 $\varphi$ 上 $\mathcal R(u_\varepsilon v)\ge0$ 的二次型成立。这些 $\varphi$ 稠密：虚轴上 $\cos(\pi s)$ 为正，若与所有 $\cos(\pi s)\psi(s)$ 正交，对固定高斯的全部虚轴平移测试，可化成某个 Gaussian 加权的 $L^1$ 函数在一条实线上 Laplace 变换恒零；该变换整，故由 Fourier 唯一性函数为零。具体地，取 $\psi(it)=e^{-a(t-b)^2}$，权函数为原被检验向量乘 $\cosh(\pi t)e^{-at^2}$，再测试 $e^{2abt}$ 即可。故有界二次型处处非负。

g) 对正的 $u_\varepsilon$，$\mathcal R(v)=0$、f) 与习题 26 d) 给 $\mathcal R(f(u_\varepsilon)v)\ge0$。把定义于正半轴的 $f$ 连续延至零后使用该习题。由 c) 并令 $\varepsilon\downarrow0$，得到 $\int fg\,d\mu\ge0$，其中支配函数为 $\|f\|_\infty|g|$。加权 Fourier 对偶积分公式（用 $x^{-\sigma}f,x^\sigma g$）与 f) 所显示的变换式给第二条不等式。此处 $f$ 须满足本题开头的端点界，任意无界 Löwner 函数可能使题给 Mellin 积分无定义。

h) 令 $q(\sigma+it)=\widehat f(-\sigma-it)\sin(\pi(\sigma+it))$。g) 表明对所有这类 $H$，与相关函数 $\int\overline{H(\tau-t)}H(\tau)\,d\tau$ 配对非负。取 $H$ 为同宽、积分归一的高斯以系数 $t_j$ 叠加，中心取 $\operatorname{Im}(z_j)/2$，其确是某个允许的 $\psi$ 在竖线上的限制。宽度趋零，相关函数成为各中心差上的点质量和。$q$ 连续且至多按固定指数增长，高斯尾允许取极限。所得就是题中有限矩阵的正性。

i) 由 Bochner 定理，在每条竖线有 $r$ 轴上的有限正测度 $\rho_\sigma$，其 Fourier 变换为 $q(\sigma+it)/\pi$。这些正定函数在各竖线上满足 $|q(\sigma+it)|\le q(\sigma)$，所以 $q$ 在每条闭子条带有统一界。对任意 $\eta\in C_c^\infty(\mathbb R)$，用反演写
$$
\int \eta(r)e^{-\sigma r}\,d\rho_\sigma(r)
=\frac1{2\pi}\int_{\mathbb R}\frac{q(\sigma+it)}{\pi}
          \left(\int_{\mathbb R}\eta(r)e^{-(\sigma+it)r}\,dr\right)dt.
$$
内层整函数在闭子条带沿虚方向快速衰减，故右侧可移动积分线，与 $\sigma$ 无关。于是 $e^{-\sigma r}\rho_\sigma$ 是同一正测度；通过 $x=e^r$ 记为 $\nu_0$。有 $\int x^\sigma d\nu_0=q(\sigma)/\pi$。因 $0\le f(x)\le C x/(1+x)$，$\sigma\downarrow0$ 时这些量有界，Fatou 给 $\nu_0$ 有限。又可用 $1+x^{\sigma_0}$ 支配 $x^\sigma$（$0<\sigma\le\sigma_0<1$），故 $\widehat\nu_0(it)=\lim_{\sigma\downarrow0}q(\sigma+it)/\pi$。原式虚轴上的 $\widehat f(-it)\sin(i\pi t)$ 应取这个边界值；单独的 $\widehat f(-it)$ 的绝对收敛 Mellin 积分一般不存在。

j) 反射 $\nu=\check\nu_0$ 仍有限，其 Mellin 变换为 $q(-s)/\pi$ 于 $-1<\operatorname{Re}s<0$。令 $F(x)=\int\alpha(x/t)\,d\nu(t)$。Tonelli/Fubini 给 $\widehat F(s)=\widehat\alpha(s)\widehat\nu(s)=\widehat f(s)$ 于该带。固定一条竖线后用 $L^1$ Fourier 唯一性，得到 $F=f$ 几乎处处，再由连续性得处处相等。最后 $f(x)/x=\int(x+t)^{-1}d\nu(t)$，令 $x\downarrow0$ 用单调收敛，得到 $\int t^{-1}d\nu(t)$ 等于有限的零端导数，正是习题 25 f) 的测度条件。

---
