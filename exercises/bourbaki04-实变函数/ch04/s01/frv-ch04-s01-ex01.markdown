## 题面

a) 沿用 IV, p.~165 的记号，假设 $\mathbf{f}$ 在 $\mathrm{J} \times \mathrm{S}$ 上一致连续。不用选择公理证明 IV, p.~166 的命题 3。（设 $\delta$ 使得关系 $|t_2 - t_1| \leqslant \delta$ 、$\| \mathbf{x}_2 - \mathbf{x}_1 \| \leqslant \delta$ 蕴含 $\| \mathbf{f}(t_2, \mathbf{x}_2) - \mathbf{f}(t_1, \mathbf{x}_1) \| \leqslant \varepsilon$ ；把 J 分成长度 $\leqslant \inf(\delta, \delta / M)$ 的区间，并用归纳法定义近似解。）

b) 当 E 是有限维且 f 在 $I \times H$ 上是利普希茨的时，不用选择公理证明 IV, p.~166 的命题 3。（注意，对每个 $\delta > 0$ ，存在 S 的有限多个点 $x_{i}$ ，使得 S 的每个点都以 $\leqslant \delta$ 的距离靠近某个 $x_{i}$ ；然后照 a) 的做法进行，考虑规则函数 $t \mapsto \mathbf{f}(t, \mathbf{x}_{i})$ ，它们的个数是有限的。）

## 解答

**a)** 在欲求解的紧区间上取有限等分 $t_0<t_1<\cdots<t_N$，网格长度不超过 $\min(\delta,\delta/M)$（$M=0$ 时用常值解）。令 $u(t_0)=x_0$，逐段定义
$$
u(t)=u(t_j)+(t-t_j)f(t_j,u(t_j)),\qquad t_j\le t\le t_{j+1}.
$$
归纳得 $\|u(t)-x_0\|\le M|t-t_0|<r$，所以每一步均有定义。段内 $|t-t_j|\le\delta$ 且 $\|u(t)-u(t_j)\|\le\delta$，因此段内导数误差至多 $\varepsilon$。左向区间按时间逆序构造。等分和递推均只用有限次操作。

**b)** 取 $\delta>0$ 使 $2k\delta\le\varepsilon$，固定 $S$ 内一个有限 $\delta$-网 $x_1,\ldots,x_m$。仍取网格长度至多 $\delta/M$。在 $t_j$ 取使 $\|u(t_j)-x_i\|\le\delta$ 的最小指标，令
$$
u(t)=u(t_j)+\int_{t_j}^t f(s,x_i)\,ds .
$$
各被积函数规则，段内导数等于 $f(t,x_i)$（可数多个例外点除外）。速度仍由 $M$ 控制，且 $\|u(t)-x_i\|\le2\delta$，故导数误差至多 $2k\delta$。反向同理。只需预先固定这有限个点，后续选点完全由最小指标确定。

---
