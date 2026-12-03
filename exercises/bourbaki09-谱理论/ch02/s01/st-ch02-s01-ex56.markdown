## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个非零实数 t，我们记 $s(t) = t/|t|$，并置 $s(0) = 0$（符号函数）。

若 E 是一个拓扑向量空间，$(x_{h})_{h\in\mathbf{Z}}$ 是 E 的元素的一个族，我们称通项为 $x_{h}$ 的级数在 E 中对称收敛到 $x\in E$，如果序列 $(s_{n})_{n\geqslant1}$（由

$$
s _ {n} = \sum_ {- n \leqslant h \leqslant n} x _ {h}
$$

所定义）在 E 中收敛到 $x$。

局部紧拓扑空间 X 上的概率测度是总质量为 1 的正测度。我们用 $\mathcal{P}(\mathrm{X})$ 表示 X 上概率测度所成的集合。

除另有说明外，G 表示一个局部紧交换拓扑群。

我们置

$$
k (z) = \left(\frac {\sin (\pi z)}{\pi z}\right) ^ {2}
$$

（若 $z \in \mathbf{C} - \mathbf{Z}$）且 $k(z) = 1$（若 $z \in \mathbf{Z}$）。函数 $k$ 属于空间 $\mathcal{E}_{1/2}$（习题 36）。

**a)** 对每个复数 $z \in \mathbf{C} - \mathbf{Z}$，有

$$
\sum_ {n \in {\bf Z}} \frac {1}{(z - n) ^ {2}} = \left(\frac {\pi}{\sin (\pi z)}\right) ^ {2}
$$

（应用 Poisson 公式）。

**b)** 对 $z \in \mathbf{C} - \mathbf{Z}$，我们定义

$$
h (z) = \Big (\frac {\sin (\pi z)}{\pi} \Big) ^ {2} \Big \{\sum_ {n \in \mathbf {Z}} \frac {\mathrm{s} (n)}{(z - n) ^ {2}} + \frac {2}{z} \Big \},
$$

其中 $s(n)$ 表示符号函数。函数 h 延拓为一个属于空间 $E_{2}$ 的整函数。我们置 $b = h + k$。

**c)** 对每个 $x \in \mathbf{R}$，有 $1 - k(x) \leqslant h(x) \leqslant 1$。

**d)** 对每个 $x \in R$，有 $|\mathrm{s}(x) - h(x)| \leqslant k(x)$。

**e)** 我们有 $b \geqslant s$；函数 b−s 在 R 上可积且满足 $\int(b - s) = 1$。f) 设 $\alpha < \beta$ 是实数，$\varphi$ 是区间 $[\alpha, \beta]$ 的特征函数。函数 $f_{\alpha,\beta}(z) = \frac{1}{2}(b(\beta - z) + b(z - \alpha))$ 满足 $\varphi \leqslant f_{\alpha,\beta}$ 且 $\int_{\mathbf{R}}(f_{\alpha,\beta} - \varphi) = 1$。

$g)$ *存在整函数 $\sigma$ 使得 $f_{\alpha,\beta}(x)=|\sigma(x)|^{2}$（对所有 $x\in\mathbf{R}$）。$\sigma$ 在 $\mathbf{R}$ 上的限制的 Fourier 变换的支集含于 $[-1/2,1/2].*$*

## 解答

题面的 $k$ 应在 $z=0$ 取 $1$，在非零整数处取 $0$。这样是整函数，按习题 36 的类型定义属于 $\mathcal E_1$（法文原书此处的 $\mathcal E_{1/2}$ 与所给公式不符）。

**a)** 由习题 1，$\widehat k(y)=(1-|y|)_+$，故 Poisson 求和给 $\sum_{n\in\mathbf Z}k(x-n)=1$。求和局部一致，可从绝对收敛的周期化与其 Fourier 系数直接得到这一式。在非整数实点除以 $(\sin\pi x/\pi)^2$，再用解析恒等定理即得复数公式。

**b)** 部分分式和在避开整数的紧集正常收敛。$\sin^2\pi z$ 消去每处二阶极点，也消去 $z=0$ 的一阶极点。到整数距离 $\ge1/4$ 时，括号中的和与 $2/z$ 一致有界（按整数到 $\Re z$ 的距离比较平方倒数）。乘以正弦平方给 $|h(z)|\le C e^{2\pi|\Im z|}$，在避开的圆盘内用最大值原理给同样类型的界。因此 $h\in\mathcal E_1$，尤其属于题给的 $\mathcal E_2$。$h$ 是奇函数。

**c)** 该不等式的范围是 $x\ge0$；$x<0$ 时应由奇性改写。对 $x>0$ 的非整数，a) 给
$$
1-h(x)=\left(\frac{\sin\pi x}{\pi}\right)^2
\left(\frac1{x^2}+2\sum_{n\ge1}(x+n)^{-2}-\frac2x\right).
$$
设 $v(t)=(x+t)^{-2}$。单调性给 $\sum_{n\ge1}v(n)\le\int_0^\infty v=1/x$，而区间上用凸函数的梯形上界给 $\int_0^\infty v\le v(0)/2+\sum_{n\ge1}v(n)$。二者分别得到 $1-h\le k$ 和 $1-h\ge0$，整数点取连续延拓。$x=0$ 时 $h(0)=0$、$k(0)=1$。

**d)** 正半轴用 c)，负半轴由 $h$ 与 $\mathrm s$ 奇而 $k$ 偶得到，原点也成立。

**e)** $0\le b-\mathrm s\le2k$。积分中 $h-\mathrm s$ 奇且可积，故 $\int(b-\mathrm s)=\int k=\widehat k(0)=1$。

**f)** 开区间内与区间外用两个符号函数的半和；端点须用 $b(0)=1$，另一项 $b(\beta-\alpha)\ge1$。积分时端点不影响，故误差积分是两个 e) 积分的半和 $1$。

**g)** 令 $F=f_{\alpha,\beta}$。它非负、在实轴 $O((1+|x|)^{-2})$，从 e) 的控制可见，且在 $\mathcal E_1$，故由习题 36 的 $L^2$ Paley–Wiener 定理有 $\operatorname{supp}\widehat F\subset[-1,1]$。取正整数 $L\to\infty$，把 $F$ 以周期 $L$ 周期化为 $F_L(x)=\sum_j F(x+jL)$。它非负且一致有界，并在任意有界实区间一致趋于 $F$。其 Fourier 系数为 $L^{-1}\widehat F(m/L)$，故它是次数 $M\le L$ 的三角多项式。由 Fejér–Riesz 因式分解得 $F_L(x)=|P_L(e^{2\pi ix/L})|^2$，$\deg P_L\le M$。该分解也可由普通多项式根配对得到：乘以 $w^M$ 后，单位圆外内的根成互反共轭对，圆上根因非负性有偶重数，各选一半。
令 $\sigma_L(z)=e^{-\pi i Mz/L}P_L(e^{2\pi iz/L})$。对上半平面在单位圆盘用最大模原理控制 $P_L$，对下半平面用反序多项式控制。由实轴一致界得 $|\sigma_L(z)|\le C e^{\pi|\Im z|}$，常数与 $L$ 无关。取一个在复平面紧集一致收敛的子列，极限整函数 $\sigma$ 满足 $|\sigma(x)|^2=F(x)$，故 $\sigma|_\mathbf R\in L^2$，且 $\sigma\in\mathcal E_{1/2}$。再用习题 36 得最后的支集断言。

---
