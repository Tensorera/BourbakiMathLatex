## 题面

\* a) 设 $\mathrm{I} = [0, +\infty[$ ；若 $\mathbf{f}$ 在 $\mathrm{I} \times \mathrm{E}$ 上以一个规则函数 $k(t) > 0$ 为利普希茨函数，且积分 $\int_0^{+\infty} k(t) dt$ 收敛，证明方程 $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ 的每个积分都在整个 $\mathrm{I}$ 上有定义。

b) 进一步，若积分 $\int_{0}^{+\infty}\|\mathbf{f}(t,\mathbf{x}_{0})\|dt$ （对某一点 $x_{0}\in E$ ）收敛，证明 $\mathbf{x}^{\prime}=\mathbf{f}(t,\mathbf{x})$ 的每个积分当 t 趋于 $+\infty$ 时趋于一个有限极限（先证明每个积分当 t 趋于 $+\infty$ 时有界）。

## 解答

**a)** 记 $g(t)=\|f(t,x_0)\|$。对任意包含初值时间 $t_1$ 的紧时间区间 $K\subset I$，$g,k$ 规则而有界；由积分方程与 Grönwall，
$$
\|u(t)-x_0\|\le
\left(\|u(t_1)-x_0\|+\int_K g(s)\,ds\right)\exp\!\left(\int_K k(s)\,ds\right)
\quad(t\in K).
$$
向左用反向时间。于是任何在 $I$ 中的有限端点附近速度均有界，$u$ 有范数极限，局部定理给出跨端点延拓。故最大积分定义在全 $I$；这一小问只需要 $k$ 局部有界。

**b)** 把 a) 的界取于 $[t_1,t]$，用两个无穷积分的有限性得到 $\|u(t)-x_0\|\le B$。对 $t>s\ge t_1$，
$$
\|u(t)-u(s)\|\le \int_s^t(g(\tau)+Bk(\tau))\,d\tau .
$$
右侧随 $s\to\infty$ 一致趋零，由 $E$ 的完备性得有限极限。

---
