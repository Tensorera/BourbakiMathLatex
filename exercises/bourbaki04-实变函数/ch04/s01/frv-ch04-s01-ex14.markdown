## 题面

\* a) 设 $\omega(t,z)$ 是一个连续实函数，$\geqslant 0$ ，对 $0 < t \leqslant a$ 与 $z \geqslant 0$ 有定义。假设 $z = 0$ 是 $z' = \omega(t,z)$ 的唯一积分，它对 $0 < t \leqslant a$ 有定义，且满足 $\lim_{t \to 0} z(t) = 0$ 与 $\lim_{t \to 0} z(t)/t = 0$ 。设 $\mathrm{I} = [\mathrm{t}_0, t_0 + a[$ ，设 $\mathrm{S}$ 是一个以 $\mathbf{x}_0$ 为中心的球（在 $\mathrm{E}$ 中），$\mathbf{f}$ 是一个由 $\mathrm{I} \times \mathrm{S}$ 到 $\mathrm{E}$ 中的映射，使得对任意 $t \in \mathrm{I}$ 、$\mathbf{x}_1 \in \mathrm{S}$ 与 $\mathbf{x}_2 \in \mathrm{S}$ 有 $\|\mathbf{f}(t, \mathbf{x}_1) - \mathbf{f}(t, \mathbf{x}_2)\| \leqslant \omega(|t - t_0|, \| \mathbf{x}_1 - \mathbf{x}_2 \|)$ 。证明：在一个以 $t_0$ 为左端点、含于 $\mathrm{I}$ 的区间上，方程 $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ 只能有一个解 $\mathbf{u}$ 满足 $\mathbf{u}(t_0) = \mathbf{x}_0$ 。（用反证法：若 $\mathbf{v}$ 是 $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ 的第二个积分，从下方估计 $\|\mathbf{u}(t) - \mathbf{v}(t)\|$ 于一个以 $t_0$ 为左端点的区间上（借助 exerc. 13 b)），从而得出矛盾。）

应用于 $\omega(t, z) = k(z/t)$ （其中 $0 \leqslant k < 1$ ）的情形 (cf.~IV, p.~200, exerc. 8)。

b) a) 的结果适用于 $\omega(t,z)=z/t$ ；但在这种情形用一个例子证明：若 u、v 是以 $\varepsilon$ 为精度的 $\mathbf{x}^{\prime}=\mathbf{f}(t,\mathbf{x})$ 的两个近似积分，取值 $x_{0}$ 于点 $t_{0}$ ，则不可能用一个只依赖于 t（而不依赖于函数 f）的数从上方控制 $\|\mathbf{u}(t)-\mathbf{v}(t)\|$ 。（取 f 为一个由 $R_{+}\times R$ 到 R 中的连续映射，它对 $t\geqslant\alpha$ 以及对 $0<t<\alpha$ 且 $|x|\leqslant t^{2}/(\alpha-t)$ 等于 x/t，而在其余的点 $(t,x)$ 处与 x 无关。）

c) 设 $\theta$ 是一个连续实函数，$\geqslant 0$ 于区间 $[0, a]$ 上。证明：若积分 $\int_0^a \frac{\theta(t)}{t} dt$ 收敛，则 $a)$ 的结果适用于 $\omega(t, z) = \frac{1 + \theta(t)}{t} z$ ；另一方面，若 $\int_0^a \frac{\theta(t)}{t} dt$ 为无穷，给出一个连续函数 $\mathbf{f}$ 的例子，使得 $\| \mathbf{f}(t, \mathbf{x}_1) - \mathbf{f}(t, \mathbf{x}_2) \| \leqslant \frac{1 + \theta(|t - t_0|)}{|t - t_0|} \| \mathbf{x}_1 - \mathbf{x}_2 \|$ ，但方程 $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ 有无穷多个积分等于 $\mathbf{x}_0$ 于点 $t_0$（方法与 $b$ 的类似）。

## 解答

**a)** 本章的积分假设保证同一初值两积分在 $t_0$ 的右导数相同（若是严格解，直接由方程得到）。平移 $t_0=0$，则 $d(t)=\|u(t)-v(t)\|=o(t)$；且在正时间 $d'\le\omega(t,d)$，用绝对连续或右上 Dini 导数表述均可。

若 $d(b)>0$ 于某个 $b\in(0,a)$，取 $0<\eta<d(b)$。从 $z(a)=\eta$ 反向求解标量方程，采用 $\omega(t,0)=0$，解到零即续以零。因为 $\omega\ge0$，反向解留在 $[0,\eta]$，故可延至任意正时间。若在 $b$ 时为零，这个解已给出矛盾，否则固定其在 $b$ 的值。对任意 $0<\delta<b$，在 $[\delta,b]$ 取这个初值对应的反向最小积分，可用习题 13 的反向比较证明它不超过 $d$，因 $d(b)>\eta$。最小积分仍非负：必要时停止在零并续以零，或由反向解的非增性直接判断。在 $[\delta,b]$ 内截取时也可把负值侧的 $\omega$ 延为零。让 $\delta\downarrow0$，在正时间的每个紧区间用 Ascoli 对角取极限，再拼到原来 $[b,a]$ 上的解。所得解 $0\le z(t)\le d(t)$ 对 $0<t\le b$ 成立，所以 $z(t)=o(t)$，但 $z(a)=\eta>0$，矛盾。对于 $\omega(t,z)=kz/t$，解为 $Ct^k$，条件 $z(t)/t\to0$ 对 $k<1$ 只允许 $C=0$。

**b)** 对 $k=1$ 仍只允许 $C=0$。取 $\alpha>0$，在 $0<t<\alpha$ 令 $f(t,x)=t^{-1}\operatorname{clip}_{t^2/(\alpha-t)}(x)$，其中截断把实数投影到 $[-t^2/(\alpha-t),t^2/(\alpha-t)]$。在 $t\ge\alpha$ 令 $f=x/t$，在零时为零。它连续，且空间 Lipschitz 常数为 $1/t$。取 $v=0$，另取 $u'=f(t,u)+\varepsilon,\ u(0)=0$ 的解。因在 $u\ge0$ 时 $f\ge0$，解满足 $u(t)\ge\varepsilon t$，局部连续性和正时间的线性增长界保证可到达任意有限时间。对 $t\ge\alpha$ 求解线性方程，得到
$$
u(t)\ge\varepsilon t\bigl(1+\log(t/\alpha)\bigr).
$$
固定正时间让 $\alpha\downarrow0$，即得所需结论。

**c)** 记 $q(t)=\exp(-\int_t^a\theta(s)\,ds/s)$。标量比较方程的解是 $Ctq(t)$；积分收敛时 $q(0+)>0$，故仍满足 a) 的标量唯一性条件。积分发散时 $q(0+)=0$。在 $t\ne0$ 取
$$
f(t,x)=\frac{1+\theta(|t|)}{t}\operatorname{clip}_{|t|\sqrt{q(|t|)}}(x),\qquad f(0,x)=0.
$$
截断使 $|f(t,x)|\le(1+\theta(|t|))\sqrt{q(|t|)}\to0$，故 $f$ 连续并满足题给 Lipschitz 界。对每个 $|C|\le1$，函数 $u_C(t)=Ctq(|t|)$ 在 $0$ 续以零后处处满足方程，且在零的导数也是零。这些积分彼此不同。

---
