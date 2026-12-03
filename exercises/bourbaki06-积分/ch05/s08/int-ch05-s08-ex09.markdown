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

---
