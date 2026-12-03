## 题面

\* a) 设 $\omega(t,z)$ 是一个连续实函数，$\geqslant 0$ ，对 $0 < t \leqslant a$ 与 $z \geqslant 0$ 有定义。假设 $z = 0$ 是 $z' = \omega(t,z)$ 的唯一积分，它对 $0 < t \leqslant a$ 有定义，且满足 $\lim_{t \to 0} z(t) = 0$ 与 $\lim_{t \to 0} z(t)/t = 0$ 。设 $\mathrm{I} = [\mathrm{t}_0, t_0 + a[$ ，设 $\mathrm{S}$ 是一个以 $\mathbf{x}_0$ 为中心的球（在 $\mathrm{E}$ 中），$\mathbf{f}$ 是一个由 $\mathrm{I} \times \mathrm{S}$ 到 $\mathrm{E}$ 中的映射，使得对任意 $t \in \mathrm{I}$ 、$\mathbf{x}_1 \in \mathrm{S}$ 与 $\mathbf{x}_2 \in \mathrm{S}$ 有 $\|\mathbf{f}(t, \mathbf{x}_1) - \mathbf{f}(t, \mathbf{x}_2)\| \leqslant \omega(|t - t_0|, \| \mathbf{x}_1 - \mathbf{x}_2 \|)$ 。证明：在一个以 $t_0$ 为左端点、含于 $\mathrm{I}$ 的区间上，方程 $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ 只能有一个解 $\mathbf{u}$ 满足 $\mathbf{u}(t_0) = \mathbf{x}_0$ 。（用反证法：若 $\mathbf{v}$ 是 $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ 的第二个积分，从下方估计 $\|\mathbf{u}(t) - \mathbf{v}(t)\|$ 于一个以 $t_0$ 为左端点的区间上（借助 exerc. 13 b)），从而得出矛盾。）

应用于 $\omega(t, z) = k(z/t)$ （其中 $0 \leqslant k < 1$ ）的情形 (cf.~IV, p.~200, exerc. 8)。

b) a) 的结果适用于 $\omega(t,z)=z/t$ ；但在这种情形用一个例子证明：若 u、v 是以 $\varepsilon$ 为精度的 $\mathbf{x}^{\prime}=\mathbf{f}(t,\mathbf{x})$ 的两个近似积分，取值 $x_{0}$ 于点 $t_{0}$ ，则不可能用一个只依赖于 t（而不依赖于函数 f）的数从上方控制 $\|\mathbf{u}(t)-\mathbf{v}(t)\|$ 。（取 f 为一个由 $R_{+}\times R$ 到 R 中的连续映射，它对 $t\geqslant\alpha$ 以及对 $0<t<\alpha$ 且 $|x|\leqslant t^{2}/(\alpha-t)$ 等于 x/t，而在其余的点 $(t,x)$ 处与 x 无关。）

c) 设 $\theta$ 是一个连续实函数，$\geqslant 0$ 于区间 $[0, a]$ 上。证明：若积分 $\int_0^a \frac{\theta(t)}{t} dt$ 收敛，则 $a)$ 的结果适用于 $\omega(t, z) = \frac{1 + \theta(t)}{t} z$ ；另一方面，若 $\int_0^a \frac{\theta(t)}{t} dt$ 为无穷，给出一个连续函数 $\mathbf{f}$ 的例子，使得 $\| \mathbf{f}(t, \mathbf{x}_1) - \mathbf{f}(t, \mathbf{x}_2) \| \leqslant \frac{1 + \theta(|t - t_0|)}{|t - t_0|} \| \mathbf{x}_1 - \mathbf{x}_2 \|$ ，但方程 $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ 有无穷多个积分等于 $\mathbf{x}_0$ 于点 $t_0$（方法与 $b$ 的类似）。

## 解答

---
