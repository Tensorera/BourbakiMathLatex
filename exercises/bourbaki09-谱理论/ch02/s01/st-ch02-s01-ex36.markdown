## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个非零实数 t，我们记 $s(t) = t/|t|$，并置 $s(0) = 0$（符号函数）。

若 E 是一个拓扑向量空间，$(x_{h})_{h\in\mathbf{Z}}$ 是 E 的元素的一个族，我们称通项为 $x_{h}$ 的级数在 E 中对称收敛到 $x\in E$，如果序列 $(s_{n})_{n\geqslant1}$（由

$$
s _ {n} = \sum_ {- n \leqslant h \leqslant n} x _ {h}
$$

所定义）在 E 中收敛到 $x$。

局部紧拓扑空间 X 上的概率测度是总质量为 1 的正测度。我们用 $\mathcal{P}(\mathrm{X})$ 表示 X 上概率测度所成的集合。

除另有说明外，G 表示一个局部紧交换拓扑群。

设 $\sigma$ 是一个正实数。我们用 $\mathcal{E}_{\sigma}$ 表示由满足如下条件的整函数 $f$（在 $\mathbf{C}$ 上）所成的复向量空间：对每个实数 $\varepsilon > 0$，有

$$
| f (z) | = \mathrm{O} (e ^ {2 \pi (\sigma + \varepsilon) | z |}), \quad \text { as } | z | \to + \infty .
$$

**a)** 假设 $\sigma > 0$。设 $g \in \mathrm{L}^2([- \sigma, \sigma])$。函数

$$
f (z) = \int_ {- \sigma} ^ {\sigma} g (x) e ^ {- 2 i \pi x z} d x
$$

属于 $\mathcal{E}_{\sigma}$。$f$ 在 $\mathbf{R}$ 上的限制属于 $\mathrm{L}^2 (\mathbf{R})$。

设 $f \in \mathcal{E}_{\sigma}$，使得 $f$ 在 $\mathbf{R}$ 上的限制属于 $\mathrm{L}^2(\mathbf{R})$。设 $g \in \mathrm{L}^2(\mathbf{R})$ 是 $f$ 在 $\mathbf{R}$ 上的限制的 Fourier 变换。本习题的目标是证明 $g$ 的支集含于 $[-\sigma, \sigma]$；由问题 $a$)，这就给出了空间 $\mathcal{E}_{\sigma}$ 的一个刻画（“Paley–Wiener 定理”）。

**b)** 对每个实数 $\theta$，函数

$$
h _ {\theta} (z) = e ^ {- i \theta} \int_ {0} ^ {+ \infty} f (r e ^ {- i \theta}) \exp (- 2 \pi z r e ^ {- i \theta}) d r
$$

在 C 的半平面 $H_{\theta}$ 中是全纯的，该半平面由不等式

$$
\mathcal {R} (z) \cos (\theta) + \mathcal {I} (z) \sin (\theta) > \sigma .
$$

**c)** 若 $\theta_{1}$ 与 $\theta_{2}$ 满足 $|\theta_{1} - \theta_{2}| < \pi$，则 $h_{\theta_1}|\mathrm{H}_{\theta_1} \cap \mathrm{H}_{\theta_2} = h_{\theta_2}|\mathrm{H}_{\theta_2} \cap \mathrm{H}_{\theta_1}$。（应用 Cauchy 公式。）

**d)** 函数 $h_{0}$（相应地，$h_{\pi}$）在由 $z \in C$（满足 $\mathcal{R}(z) > 0$，相应地，$\mathcal{R}(z) < 0$）所组成的开集中是全纯的。

**e)** 设 $U = C - i[-\sigma, \sigma]$。存在 U 上唯一的全纯函数 h，使得 $h(z) = h_{0}(z)$（当 $\mathcal{R}(z) > 0$ 时），且 $h(z) = h_{\pi}(z)$（当 $\mathcal{R}(z) < 0$ 时）。

**f)** 当 $x \rightarrow 0$（沿 > 0 的值）时，诸函数

$$
y \mapsto h _ {0} (x + i y) - h _ {\pi} (- x + i y)
$$

收敛到 $g$（在 $\mathrm{L}^2 (\mathbf{R})$ 中）。

**g)** 由此得出 g 在 $[-\sigma, \sigma]$ 之外几乎处处为零。

## 解答

采用 $\widehat F(\xi)=\int F(t)e^{-2\pi i t\xi}\,dt$ 的约定。

**(a)** 紧区间上的 $g$ 属于 $L^1$，而指数及其任意阶导数在 $z$ 的紧集上有关于 $t$ 的一致界，因而可逐次积分求导，所得 $f$ 整。且 $|f(z)|\le \|g\|_1e^{2\pi\sigma|\operatorname{Im}z|}$，故 $f\in\mathcal E_\sigma$。把 $g$ 延零，$f|_{\mathbb R}=\widehat g$ 在 $L^2$ 中成立，由 Plancherel 得断言。

**(b)** 对 $H_\theta$ 的任一紧集，取 $\varepsilon>0$ 使 $\operatorname{Re}(ze^{-i\theta})\ge\sigma+2\varepsilon$。被积函数及关于 $z$ 的导数在无穷端均受 $C(1+r)^m e^{-2\pi\varepsilon r}$ 控制，故积分全纯。

**(c)** 固定交集中的 $z$。令先后顺序满足 $\theta_1<\theta_2$。在两角之间 $\operatorname{Re}(ze^{-i\theta})$ 仍严格大于 $\sigma$；因为两端落在同一个模 $2\pi$ 的余弦超水平区间，其间距小于 $\pi$，而间隔的另一个弧长大于 $\pi$。在沿两射线和半径 $R$ 的圆弧围成的扇形上，对整函数 $f(w)e^{-2\pi zw}$ 用 Cauchy 定理。圆弧积分以 $R$ 乘指数衰减而趋零，得两射线积分相同。

**(d)** 当 $\operatorname{Re}z>0$，由 Cauchy–Schwarz，$f(t)e^{-2\pi zt}$ 在 $t>0$ 上可积。若实部在紧集上有一致正下界，则对每阶导数也可用同一论证，因此积分在整个右半平面全纯。左半平面的 $h_\pi(z)=-\int_{-\infty}^0 f(t)e^{-2\pi zt}dt$ 同理。

**(e)** 在右、左半平面用 (d)，在 $\operatorname{Im}z>\sigma$ 用 $h_{\pi/2}$，在 $\operatorname{Im}z<-\sigma$ 用 $h_{-\pi/2}$。由 (c) 它们在原先的半平面交集中一致（对左边与下方可把 $\pi$ 写作 $-\pi$），由恒等定理在扩大后的连通交集中仍一致。这四个开集覆盖 $U$，故给出全纯拼接，且 $U$ 连通保证唯一。

**(f)** 对 $x>0$，题中的差正是 $t\mapsto f(t)e^{-2\pi x|t|}$ 的 Fourier 变换在 $y$ 处的值。此函数在 $L^1\cap L^2$，并由支配收敛在 $L^2$ 中趋 $f|_{\mathbb R}$，故由 Plancherel 得题意。

**(g)** 在任一与 $[-\sigma,\sigma]$ 不交的紧区间上，(e) 使 (f) 的差一致趋零，因为两个自变量同时逼近同一个 $iy\in U$。结合 $L^2$ 收敛，$g$ 在每个这样的紧区间上几乎处处为零，故支集包含于 $[-\sigma,\sigma]$。

---
