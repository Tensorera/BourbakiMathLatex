## 题面

设 $\mathrm{X}$ 是一个局部紧空间，$\alpha$ 是一个有限数值函数 $\geqslant 0$（在 $\mathrm{X}$ 上），使得对每个紧子集 $\mathrm{K}$（$\mathrm{X}$ 的），$\sum_{x\in \mathrm{K}}\alpha (x)$ 是有限的；设 $\mu$ 是正测度

它由质量 $\alpha(x)$ 定义在 X 上（Ch. III, §1, No. 3, 例 I）。

**a)** 试证：对每个函数 $f \geqslant 0$（在 $X$ 上下半连续），有 $\mu^{*}(f) = \sum_{x \in X} \alpha(x)f(x)$，这里约定 $\alpha(x)f(x) = 0$ 当 $\alpha(x) = 0$ 且 $f(x) = -\infty$，或者当

$$
f (x) = + \infty
$$

**b)** 时同样成立。设 $f \geqslant 0$ 是任一数值函数（定义在 $X$ 上）。试证：若 $\mu^{*}(f) < +\infty$，则 $\mu^{*}(f) = \sum_{x \in X} \alpha(x)f(x)$，其中约定与 a) 中相同。（参见习题 5。）

## 解答

**a)** 对每个 $\phi\in C_c(X)$，$\mu(\phi)=\sum_x\alpha(x)\phi(x)$ 按测度定义。若 $0\le\phi\le f$，此和至多 $\sum_x\alpha(x)f(x)$，其中 $\alpha(x)=0$ 时对应项取零。反过来，给定有限点集 $E$ 和每点的有限数 $0<a_x<f(x)$（零值点可直接略去），对每个 $x$ 在 $\{f>a_x\}$ 内选非负紧支集连续函数 $\phi_x$，使 $\phi_x(x)=a_x$、$\phi_x\le a_x$。有限个 $\phi_x$ 的最大值 $\phi$ 连续、有紧支集、$\phi\le f$，且 $\mu(\phi)\ge\sum_{x\in E}\alpha(x)a_x$。任意扩大有限点集和逼近各 $f(x)$，由下半连续函数的上积分定义得到等式。对 $f\ge0$ 只需 $0\cdot(+\infty)=0$ 的约定。

**b)** 令 $S=\sum_x\alpha(x)f(x)$。任一下半连续上界 $h\ge f$ 的上积分由 a) 至少为 $S$，故 $\mu^*(f)\ge S$。由有限性选下半连续 $g\ge f$ 且 $\mu^*(g)<\infty$。给定 $\epsilon>0$，选有限点集 $E$，使 $\sum_{x\notin E}\alpha(x)g(x)<\epsilon$。只在这些点把 $g(x)$ 降为 $f(x)$，得 $g_E\ge f$，且仍下半连续，因为其严格上水平开集只从原开集中去掉某个有限闭点集。于是
\[
\mu^*(f)\le \mu^*(g_E)
=\sum_{x\in E}\alpha(x)f(x)+\sum_{x\notin E}\alpha(x)g(x)
\le S+\epsilon .
\]
令 $\epsilon\downarrow0$ 即得结论。

---
