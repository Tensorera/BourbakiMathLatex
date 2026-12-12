## 题面

\* a) 设 $I = ]t_0 - a, t_0 + a[$ 是 $\mathbf{R}$ 中的开区间，$S$ 是以 $\mathbf{x}_0$ 为中心、$r$ 为半径的开球（在 $E$ 中），$\mathbf{f}$ 是 $I \times S$ 上的局部利普希茨函数。设 $(s, z) \mapsto h(s, z)$ 是一个 $\geqslant 0$ 函数，对 $0 \leqslant s \leqslant a$ 与 $0 \leqslant z \leqslant r$ 有定义且连续，使得对每个 $s \in [0, a]$ ，映射 $z \mapsto h(s, z)$ 是递增的；假设 $\| \mathbf{f}(t, \mathbf{x}) \| \leqslant h(|t - t_0|, \| \mathbf{x} - \mathbf{x}_0 \|)$ 在 $I \times S$ 上成立。设 $\varphi$ 是区间 $[0, \alpha]$ （$\alpha < a$ ）上一个规则函数的原函数，取值于 $[0, r[$ ，使得 $\varphi(0) = 0$ 且 $\varphi'(s) > h(s, \varphi(s))$ （在 $[0, \alpha]$ 上，除一个可数集外）。证明积分 $\mathbf{u}$ ——$\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ 的、等于 $\mathbf{x}_0$ 于点 $t_0$ 的积分——定义在 $]t_0 - \alpha, t_0 + \alpha[$ 上，并且在这个区间上 $\| \mathbf{u}(t) - \mathbf{x}_0 \| \leqslant \varphi(|t - t_0|)$ 。

b) 由 a) 推出：若 f 定义在 I × E 上，且存在一个函数 h，有定义、连续、递增且 > 0 于 [0, +∞[ 上，使得 $\int_{0}^{+\infty} dz / h(z) = +\infty$ ，并且 $\|\mathbf{f}(t, \mathbf{x})\| \leqslant h(\|x\|)$ ，则 $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ 的每个积分都在整个 I 上有定义。

## 解答

**a)** 把时间的两侧统一写成 $s\ge0$，下文处理正向，反向只需把向量场换成 $-f(t_0-s,x)$。设 $y(s)=\|u(t_0+s)-x_0\|$。在积分与 $\varphi$ 的共同定义区间的任一紧子区间上，令 $v(s)$ 为 $u(t_0+s)$ 沿半径截进闭球 $\|x-x_0\|\le\varphi(s)$ 得到的点。则 $\|u-v\|=(y-\varphi)_+$。局部 Lipschitz 性在该紧参数区间内给出
$$
\|f(t_0+s,u)-f(t_0+s,v)\|\le K\|u-v\|.
$$
事实上连接 $u(s),v(s)$ 的全部线段组成紧参数集，在其上取有限局部覆盖，并将每条线段分段应用空间 Lipschitz 界。由 $h$ 的单调性和绝对连续函数的范数导数估计，几乎处处
$$
y'(s)-\varphi'(s)\le h(s,\varphi(s))+K(y-\varphi)_+-\varphi'(s)\le K(y-\varphi)_+.
$$
对正部应用 Grönwall，得到 $y\le\varphi$。若最大积分在 $s<\alpha$ 停止，$\max_{[0,\alpha]}\varphi<r$ 且速度由紧矩形上 $h$ 的上界所控制，故 $u$ 在端点有极限，仍在 $S$ 内，可以延拓。

**b)** 以任一初值 $(t_0,x_0)$ 为中心。令 $\varphi(0)=0$，由
$$
\int_0^{\varphi(s)}\frac{dz}{2h(\|x_0\|+z)}=s
$$
定义 $\varphi$。发散假设保证 $\varphi$ 在 $s\ge0$ 上存在，且 $\varphi'=2h(\|x_0\|+\varphi)$. 在任一有限时间段上取足够大的半径，使用 a) 的单向论证及 $\|f(t,x)\|\le h(\|x_0\|+\|x-x_0\|)$，即得任一位于 $I$ 内的有限端点均可到达。

---
