## 题面

**a)** 设 E 为复 Banach 空间，$f: \mathbf{C} \to \mathbf{E}$ 为整函数，$\theta \mapsto \mathrm{P}(\theta) = \sum_{\mu=k}^{m} c_{\mu} e^{\mu i\theta}$ 为三角多项式（$c_k \neq 0$）。假设当 $|\mathrm{P}(\theta)| \cdot \|f(re^{i\theta})\| \leqslant \mathrm{Mr}^{\alpha}$ 时 $r \geqslant r_0$（M、$r_0$、$\alpha$ 为常数，均 $\geqslant 0$）。则 $f$ 是次数 $\leqslant \alpha$ 的多项式。（设 $f(\zeta) = \sum_{\nu=0}^{\infty} a_{\nu} \zeta^{\nu}$，并令

$$
\mathrm{J} (r, p) = r ^ {- p} \int_ {0} ^ {2 \pi} \mathrm{P} (\theta) f (r e ^ {i \theta}) e ^ {- (k + p) i \theta} d \theta .
$$

对 $\mathrm{J}(r,p)$，用两种不同的方式计算当 $r\to+\infty$ 时 $p>\alpha.$ 的极限。

**b)** 沿用 $a$ 的记号，若 $\alpha$ 是整数，且对每个 $\theta \in \mathbf{R}$ 有

$$
\lim _ {r \to + \infty} r ^ {- \alpha} | \mathrm{P} (\theta) | \| f (r e ^ {i \theta}) = 0,
$$

则 $f$ 是次数 $< \alpha$ 的多项式。

**c)** 设 A 为复幺 Banach 代数，x 为 A 的一个拟幂零元。假设对某个整数 n > 0，且对每个 $\theta \in R$，有

$$
\lim _ {r \to + \infty} r ^ {- n} | \cos^ {n} \theta | \cdot \| (1 - r e ^ {i \theta} x) ^ {- 1} \| = 0.
$$

则 $x^n = 0$。（利用 $b$。）

## 解答

a) 将 Taylor 展开代入题给积分。仅指标 $\nu=k+p-\mu$ 保留，故 $J(r,p)=2\pi \sum_{\mu=k}^{m}c_\mu a_{k+p-\mu}r^{k-\mu}$，其中负下标按零。极限为 $2\pi c_k a_p$。另一方面原界给 $\|J(r,p)\|\le 2\pi M r^{\alpha-p}$，故当整数 $p>\alpha$ 时极限为零，于是只余次数 $\le\alpha$。

b) 此处沿用 a) 的统一上界。当 $p=\alpha$ 时，题给逐角趋零和统一上界允许对范数估计用支配收敛，所以 $J(r,\alpha)\to0$。同一展开得 $a_\alpha=0$。

**c)** 法文原题的逐射线条件不能推出幂零。取 $E=L^1(0,1)$，对 $\Re t>0$ 定义有界算子
$$
(T(t)u)(s)=\frac1{\Gamma(t)}\int_0^s(s-v)^{t-1}u(v)\,dv.
$$
实 $t>0$ 时，Beta 积分给 $T(t)T(s)=T(t+s)$。并且 $\|T(t)\|\le1/(\Re t\,|\Gamma(t)|)$。核在 $L^1(0,1)$ 中全纯依赖于 $t$，故 $T$ 在右半平面算子范数全纯。在任何闭角域 $|\arg t|\le\phi_0<\pi/2$ 中，此界在 $t\to0$ 时是 $O(1)$（用 $\Gamma(t)=\Gamma(1+t)/t$），在无穷远处由 Stirling 公式比任意 $e^{-M|t|}$ 衰减得更快。具体地，$\log|\Gamma(re^{i\phi})|=r\cos\phi\log r+O_{\phi_0}(r+\log r)$，而 $\cos\phi\ge\cos\phi_0>0$。

令 $Q=\int_0^\infty T(t)\,dt$，在算子范数意义下积分。沿正实轴用半群公式和 Fubini，得到
$$
Q^j=\int_0^\infty\frac{t^{j-1}}{(j-1)!}\,T(t)\,dt\qquad(j\ge1).
$$
这些算子全都非零，例如它们把常函数 $1$ 送到几乎处处严格正的函数。对任意 $M>0$ 有 $\|T(t)\|\le C_Me^{-Mt}$，所以 $\|Q^j\|\le C_MM^{-j}$，从而 $Q$ 拟幂零。逐项积分其整预解式级数给
$$
(1-zQ)^{-1}=1+z\int_0^\infty e^{zt}T(t)\,dt.
$$
固定 $\arg z$ 不为 $0$ 模 $2\pi$ 时，选 $|\phi|<\pi/2$ 使 $\Re(ze^{i\phi})\le-c|z|$，其中 $c>0$ 随该射线固定。将积分路径从正实轴转到 $e^{i\phi}\mathbf R_+$。靠原点的小圆弧积分由有界性趋零，外圆弧积分由上述在闭角域的超指数衰减趋零。沿新射线 $T$ 有界，故
$$
\left\|\int_0^\infty e^{zt}T(t)\,dt\right\|
\le C_\phi\int_0^\infty e^{-c|z|u}\,du
=\frac{C_\phi}{c|z|}.
$$
所以 $(1-zQ)^{-1}$ 沿每条固定的非正实射线有界。取 $x=iQ$，唯一可能不满足该有界性的射线是 $\arg z=-\pi/2$，而在这条射线上 $\cos^n\theta=0$。因此题设的逐角极限对每个 $n>0$ 都成立，但 $x^n=i^nQ^n\ne0$。若补上 a) 的一致 $O(r^n)$ 上界，则题给结论成立：对整函数 $(1-zx)^{-1}=\sum_{j\ge0}z^jx^j$ 以 $P(\theta)=\cos^n\theta$ 应用 b)，得 $x^n=0$。

---
