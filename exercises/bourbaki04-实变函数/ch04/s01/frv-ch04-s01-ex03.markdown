## 题面

设 $S \subset H$ 是以 $\mathbf{x}_0$ 为中心、$r$ 为半径的开球，$\mathbf{f}$ 是以常数 $k > 0$ 为利普希茨常数的、在 $I \times S$ 上的利普希茨函数；再设 $t \mapsto \mathbf{f}(t, \mathbf{x}_0)$ 在 $I$ 上有界，并以 $M_0$ 表示 $\| \mathbf{f}(t, \mathbf{x}_0) \|$ （对 $t \in I$ ）的上确界。证明：对所有的 $t_0 \in I$ ，存在一个积分 $\mathbf{u}$ ——$\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ 的积分——它取值于 $S$ ，等于 $\mathbf{x}_0$ （在点 $t_0$ 处），并且定义在 $I$ 与区间 $]t_0 - \lambda, t_0 + \lambda[$ 的交上，其中

$$
\lambda = \frac {1}{k} \log \left(1 + \frac {k z}{M _ {0}}\right)
$$

（注意，有 $\| \mathbf{u}(t) - \mathbf{x}_0\| \leqslant \mathbf{M}(t - t_0) + k\int_{t_0}^t\| \mathbf{u}(s) - \mathbf{x}_0\| ds$ （对 $t > t_0$ ））。

## 解答

公式中的 $z$ 应取球半径 $r$。若 $M_0=0$，常值 $u=x_0$ 在整个 $I$ 上就是积分。以下设 $M_0>0$。在最大积分区间内，
$$
\|u(t)-x_0\|\le M_0|t-t_0|+k\left|\int_{t_0}^t\|u(s)-x_0\|\,ds\right|.
$$
两侧分别应用 Grönwall 不等式，得 $\|u(t)-x_0\|\le (M_0/k)(e^{k|t-t_0|}-1)$。若最大区间的端点属于 $I$ 且距 $t_0$ 小于 $\lambda$，此上界在该端点仍严格小于 $r$。速度由 $M_0+kr$ 控制，所以积分在端点有范数极限且极限位于 $S$，局部存在定理可以延拓。由此两端都达到所求长度或 $I$ 的边界。

---
