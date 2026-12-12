## 题面

设 $u$ 与 $v$ 为 $\mathbf{R}$ 上两个递增且右连续的数值函数，满足 $u(x) = v(x) = 0$（对 $x < 0$）。设 $w$ 为 $\mathbf{R}$ 上由下式定义的递增右连续函数：$w(t) = u(t)v(t)$（对 $t \geqslant 0$），$w(t) = 0$（对 $t < 0$）；设 $\lambda, \mu, \nu$ 分别为与 $u, v, w$ 相联系的 Stieltjes 测度（§6, 习题 5）。

对每个函数 $\mathbf{f}$（定义在 $\mathbf{R}$ 上、取值于 $\overline{\mathbf{R}}$ 或某个 Banach 空间 $\mathrm{F}$ 中），使它对应于函数 $\overline{\mathbf{f}}$（定义在 $\mathbf{R}^2$ 上，由下述条件给出：$\overline{\mathbf{f}}(x,y) = \mathbf{f}(x)$（若 $y < x$），$\overline{\mathbf{f}}(x,y) = \mathbf{f}(y)$（若 $y \geqslant x$））。证明：为使 $\mathbf{f}$ 是 $\nu$ -可积的，必须且只需 $\overline{\mathbf{f}}$ 关于乘积测度 $\lambda \otimes \mu$ 可积，此时 $\int \mathbf{f} d\nu = \iint \overline{\mathbf{f}} d\lambda d\mu$（先对区间的特征函数证明）。由此推出公式

$$
\int \mathbf {f} (x) d w (x) = \int \mathbf {f} (x) v (x -) d u (x) + \int \mathbf {f} (x) u (x +) d v (x).
$$

特别地，若 $u$ 与 $v$ 在 $\mathbf{R}$ 上连续，就得到分部积分公式

$$
\int_ {a} ^ {b} u (x) d v (x) = u (b) v (b) - u (a) v (a) - \int_ {a} ^ {b} v (x) d u (x).
$$

## 解答

令 $m:\mathbb R^2\to\mathbb R$ 为 $m(x,y)=\max(x,y)$。只需考虑承载 $\lambda\otimes\mu$ 的闭象限 $[0,\infty)^2$。$m$ 在该象限上的限制连续且适当，因为 $m^{-1}([0,b])=[0,b]^2$。对 $b\ge0$，
\[
m_*(\lambda\otimes\mu)([0,b])
=\lambda([0,b])\mu([0,b])=u(b)v(b)=\nu([0,b]).
\]
这些区间决定承载于 $[0,\infty)$ 的测度，故像为 $\nu$。适当映射的可测性与上积分换元给出 $f\circ m$ 和 $f$ 的可积性等价及其积分等式。象限外是开零测集，不影响这些结论。

按 $y<x$ 与 $x\le y$ 分割，并在各部分用 Fubini。第一部分对 $x$ 固定，内层质量是 $\mu([0,x))=v(x-)$；第二部分对 $y$ 固定，内层质量是 $\lambda([0,y])=u(y+)$，这里右连续。遂有
\[
\int f\,dw=\int f(x)v(x-)\,du(x)+\int f(x)u(x+)\,dv(x).
\]
在连续情形两边都无单点原子，用 $f=\mathbf1_{[a,b]}$ 得 $\int_a^b(v\,du+u\,dv)=u(b)v(b)-u(a)v(a)$，移项即为题给结果。

---
