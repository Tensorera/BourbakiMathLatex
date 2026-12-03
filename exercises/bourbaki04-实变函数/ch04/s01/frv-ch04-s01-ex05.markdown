## 题面

\* 设 $E$ 是实数序列 $\mathbf{x} = (x_{n})$ （满足 $\lim_{n\to \infty}x_n = 0$ ）所成的完备赋范空间，赋以范数 $\| \mathbf{x}\| = \sup_n|x_n|$ 。对每个整数 $n\geqslant 0$ ，设 $\mathbf{e}_n$ 是除下标 $n$ 的项等于 1 外其余各项都为零的序列；空间 $E$ 是二维子空间 $V_{n}$ （由 $\mathbf{e}_n$ 与 $\mathbf{e}_{n + 1}$ 生成）与闭子空间 $W_{n}$ （由那些 $\mathbf{e}_k$ ——下标异于 $n$ 与 $n + 1$ 者——生成）的直和。设 $\mathbf{f}_n$ 是 $E$ 上的连续利普希茨函数，取值于 $E$ ，在模 $W_{n}$ 的每个等价类上为常数，等于 $\mathbf{e}_{n + 1} - \mathbf{e}_n$ 于连接 $\mathbf{e}_n$ 与 $\mathbf{e}_{n + 1}$ 的直线上，并且在 $V_{n}$ 与球 $\| \mathbf{x}\| \leqslant \frac{1}{4}$ 的交上等于 0。另一方面，对每个整数 $n > 0$ ，设 $\varphi_{n}$ 是一个实函数，在区间 $\left[\frac{1}{n + 1},\frac{1}{n}\right]$ 上有定义且连续，在该区间的端点处等于 0，并且使得 $\int_{1 / n + 1}^{1 / n}\varphi_n(t)dt = 1$ 。设 $I$ 是区间 [0, 1] （在 $\mathbf{R}$ 中）；在 $I\times E$ 上考虑函数 $\mathbf{f}$ ，它取值于 $E$ ，定义如下：$\mathbf{f}(0,\mathbf{x}) = 0$ （对每个 $\mathbf{x}\in E$ ）；对 $\frac{1}{n + 1}\leqslant t\leqslant \frac{1}{n}$ ，令 $\mathbf{f}(t,\mathbf{x}) = \varphi_n(t)\mathbf{f}_n(\mathbf{x})$ 。证明 $\mathbf{f}$ 在 $I\times E$ 上连续且局部利普希茨，但存在一个积分 $\mathbf{u}$ ——方程 $\mathbf{x}' = \mathbf{f}(t,\mathbf{x})$ 的积分——它在 [0, 1] 上有定义且有界，等于 $\mathbf{e}_n$ （当 $t = 1 / n$ ），从而当 $t$ 趋于 0 时没有极限。

## 解答

---
