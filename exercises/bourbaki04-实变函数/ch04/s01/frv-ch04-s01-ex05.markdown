## 题面

\* 设 $E$ 是实数序列 $\mathbf{x} = (x_{n})$ （满足 $\lim_{n\to \infty}x_n = 0$ ）所成的完备赋范空间，赋以范数 $\| \mathbf{x}\| = \sup_n|x_n|$ 。对每个整数 $n\geqslant 0$ ，设 $\mathbf{e}_n$ 是除下标 $n$ 的项等于 1 外其余各项都为零的序列；空间 $E$ 是二维子空间 $V_{n}$ （由 $\mathbf{e}_n$ 与 $\mathbf{e}_{n + 1}$ 生成）与闭子空间 $W_{n}$ （由那些 $\mathbf{e}_k$ ——下标异于 $n$ 与 $n + 1$ 者——生成）的直和。设 $\mathbf{f}_n$ 是 $E$ 上的连续利普希茨函数，取值于 $E$ ，在模 $W_{n}$ 的每个等价类上为常数，等于 $\mathbf{e}_{n + 1} - \mathbf{e}_n$ 于连接 $\mathbf{e}_n$ 与 $\mathbf{e}_{n + 1}$ 的直线上，并且在 $V_{n}$ 与球 $\| \mathbf{x}\| \leqslant \frac{1}{4}$ 的交上等于 0。另一方面，对每个整数 $n > 0$ ，设 $\varphi_{n}$ 是一个实函数，在区间 $\left[\frac{1}{n + 1},\frac{1}{n}\right]$ 上有定义且连续，在该区间的端点处等于 0，并且使得 $\int_{1 / n + 1}^{1 / n}\varphi_n(t)dt = 1$ 。设 $I$ 是区间 [0, 1] （在 $\mathbf{R}$ 中）；在 $I\times E$ 上考虑函数 $\mathbf{f}$ ，它取值于 $E$ ，定义如下：$\mathbf{f}(0,\mathbf{x}) = 0$ （对每个 $\mathbf{x}\in E$ ）；对 $\frac{1}{n + 1}\leqslant t\leqslant \frac{1}{n}$ ，令 $\mathbf{f}(t,\mathbf{x}) = \varphi_n(t)\mathbf{f}_n(\mathbf{x})$ 。证明 $\mathbf{f}$ 在 $I\times E$ 上连续且局部利普希茨，但存在一个积分 $\mathbf{u}$ ——方程 $\mathbf{x}' = \mathbf{f}(t,\mathbf{x})$ 的积分——它在 [0, 1] 上有定义且有界，等于 $\mathbf{e}_n$ （当 $t = 1 / n$ ），从而当 $t$ 趋于 0 时没有极限。

## 解答

题给 $f$ 连续，并且“局部 Lipschitz”按本章定义只要求在空间变量上。在 $(0,x)$ 的邻域，选 $N$ 使 $x$ 的第 $n,n+1$ 坐标对 $n\ge N$ 都小于 $1/8$。若 $\|y-x\|<1/8$，则这些坐标对的范数小于 $1/4$，从而 $f_n(y)=0$。故 $f$ 在 $(0,x)$ 的某邻域内为零。在正时间附近只有有限个分段，$\varphi_n$ 在接口为零，每个分段上的空间 Lipschitz 常数局部有界。

题给符号不能产生所列端值。由 $u(1/(n+1))=e_{n+1}$ 出发，在连接直线上有明确积分
$$
u(t)=e_{n+1}+A_n(t)(e_{n+1}-e_n),\qquad
A_n(t)=\int_{1/(n+1)}^t\varphi_n(s)\,ds .
$$
唯一性给出 $u(1/n)=2e_{n+1}-e_n$。修正为在该直线上指定 $f_n=e_n-e_{n+1}$，并取非负、满足题定积分归一化的 $\varphi_n$。可用投影到 $V_n$ 后再乘一个 Lipschitz 截断构造 $f_n$，该截断在范数不超过 $1/4$ 的球上为零，在直线上为一，因为直线离零至少 $1/2$。于是
$$
u(t)=(1-A_n(t))e_{n+1}+A_n(t)e_n
$$
是 $]0,1]$ 上的有界积分。各接口两侧导数为零，且 $\|u(t)\|\le1$。端点序列 $(e_n)$ 在范数中无极限，积分不能在 $0$ 处连续延拓。原书的积分区间是 $]0,1]$。

---
