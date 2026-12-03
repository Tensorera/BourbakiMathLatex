## 题面

除非另有说明，以下巴拿赫空间与希尔伯特空间均假定为复空间。

设 E 为复巴拿赫空间，u 为 E 上的一个稠定闭部分算子。假设存在实数 $C \geqslant 0$ 与 $M \geqslant 0$ ，使得

**(i)** 集合 ]−∞, −M[ 包含于 u 的预解集；

**(ii)** 对每个整数 $n \in \mathbf{N}$ 与每个实数 $\lambda < -\mathrm{M}$ ，我们有

$$
\left\| \mathrm{R} (u, \lambda) ^ {n} \right\| \leqslant \mathrm{C} | \lambda + \mathrm{M} | ^ {- n}.
$$

**a)** 对每个实数 $y < -\mathrm{M}$ ，我们记

$$
u _ {y} = - y 1 _ {\mathrm{E}} + y ^ {2} \mathrm{R} (u, y) \in \mathcal {L} (\mathrm{E}).
$$

诸自同态 $u_{y}$ 两两可交换；对每个 $x \in \text{dom}(u)$ ，我们有 $u_{y}(x) \to u(x)$ （$y \to -\infty$ ）。

**b)** 从 $R_{+}$ 到 $\mathcal{L}(E)$ 、由 $s_{y}(t)=e^{-tu_{y}}$ 定义的映射是 E 上的连续半群，使得 $\|s_{y}(t)\|\leqslant Ce^{Mt}$ 对所有 $t\in R_{+}$ 成立。

**c)** 对所有 $y_{1}, y_{2}$ 与 $t$ （属于 $\mathbf{R}_{+}^{*}$ ），以及每个 $x$ （属于 $\mathrm{dom}(u)$ ），我们有

$$
\left\| s _ {y _ {1}} (t) x - s _ {y _ {2}} (t) x \right\| \leqslant t \mathrm{C} ^ {2} \left\| u _ {y _ {1}} (x) - u _ {y _ {2}} (x) \right\|.
$$

$d)$ 设 $t \in \mathbf{R}_{+}$ 。对 E 中每个 $x$ ，定义在 $\mathbf{R}_{+}^{*}$ 上的函数 $y \mapsto s_{y}(t)x$ 当 $y \to -\infty$ 时收敛于 E 的一个元素 $s(t)x$ 。映射 $s(t)$ 线性且连续，范数 $\leqslant \mathrm{Ce}^{\mathrm{M}t}$ 。

**e)** 映射 $t \mapsto s(t)$ 是 E 上的连续半群。

**f)** 部分算子 u 是连续半群 s 的无穷小生成元（“希尔–吉田定理”）。（首先验证 s 的无穷小生成元是 u 的一个扩张。）

$g)$ 设 $\widetilde{s}$ 为以 $u$ 为无穷小生成元的一个连续半群。我们有 $\widetilde{s} = s$ 。

## 解答

以下记 $R_y=(yI-u)^{-1}$，并按照 (a) 取 $y,y_1,y_2< -M$。题面后文出现的正实数参数范围与此不符。

**(a)** 预解式 $R_y-R_z=(z-y)R_yR_z$ 导出诸 $R_y$ 交换，故诸 $u_y$ 交换。在 $\operatorname{dom}u$ 上，$y R_y x=x+R_yu x$，趋于 $x$；又 $\|yR_y\|$ 在 $y\to-\infty$ 时一致有界，故由稠密性，$yR_y\to I$ 强收敛于整个 $E$。而 $u_y x=yR_yu x$，所以在 $\operatorname{dom}u$ 上收敛到 $u x$。

**(b)** 有界算子的指数级数给出连续半群，并且由所有次幂的预解估计，
$$
\|s_y(t)\|\le C\exp\left(ty+\frac{ty^2}{-y-M}\right)
= C e^{t\omega(y)},\qquad
\omega(y)=\frac{M(-y)}{-y-M}.
$$
这里 $M=0$ 时正是所写估计。一般 $M>0$ 时题写的 $Ce^{Mt}$ 对每个近似半群并不成立。例如 $E=\mathbb C$、$u=-M I$、$C=1$ 满足所有假设，但 $s_y(t)=e^{t\omega(y)}I$ 且 $\omega(y)>M$。所需事实是 $\omega(y)\to M$。

**(c)** 令 $A=u_{y_1},B=u_{y_2}$。两者交换，对 $r\mapsto e^{-(t-r)A}e^{-rB}x$ 求导并积分，得
$$
\|s_{y_1}(t)x-s_{y_2}(t)x\|\le
t C^2 e^{t\max(\omega(y_1),\,\omega(y_2))}\| (A-B)x\|.
$$
这是 $M=0$ 时题面的不等式。$M>0$ 时，上述标量例子取不同 $y_1,y_2$，由指数函数的中值定理即可看出题式缺少增长因子。

**(d)** 在固定 $[0,T]$ 上，$\omega(y)$ 在 $y$ 足够负时一致有界。由 (a)、(c)，对 $x\in\operatorname{dom}u$，$s_y(t)x$ 一致 Cauchy。再用 (b) 的局部一致界及定义域稠密性，得到每个 $x\in E$ 都在 $[0,T]$ 上一致收敛。极限 $s(t)$ 线性，且令 $y\to-\infty$ 后得 $\|s(t)\|\le Ce^{Mt}$。

**(e)** $s(t)x$ 关于 $t$ 连续，因它是连续轨道的局部一致极限。局部一致算子界与强连续性给出 $(t,x)\mapsto s(t)x$ 联合连续。用 $s_y(t+r)=s_y(t)s_y(r)$，强收敛及因子范数的一致有界性允许在乘积中取极限，得半群律和 $s(0)=I$。

**(f)** 对 $x\in\operatorname{dom}u$，有 $s_y(t)x-x=-\int_0^t s_y(r)u_yx\,dr$。用 (a) 及局部一致收敛，在式中取极限，得 $s(t)x-x=-\int_0^t s(r)ux\,dr$。因此 $s$ 的生成元 $U$ 扩张 $u$。取实数 $\lambda<-M$。由假设与第 5 题，$\lambda I-u$、$\lambda I-U$ 都双射到 $E$。对每个 $x\in\operatorname{dom}U$，选择 $z\in\operatorname{dom}u$ 使 $(\lambda I-u)z=(\lambda I-U)x$，由后者的单射性得 $x=z$，故 $U=u$。

**(g)** 若另有生成元相同的 $\tilde s$，取 $x\in\operatorname{dom}u$、$t>0$。在 $0<r<t$ 对 $s(t-r)\tilde s(r)x$ 求导。第 5 题 (b) 的差商计算表明两半群保持定义域且与 $u$ 交换，于是两项恰相消。乘积求导可用两半群在紧时间区间的算子界分开差商。连续取端点得到 $s(t)x=\tilde s(t)x$，由稠密性推广到整个 $E$。

---
