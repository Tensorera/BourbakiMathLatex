## 题面

**第 1 题**

令 $\mathfrak{g}$ 是 $\mathbf{K}$ 上满足下式的完备赋范李代数：

$$
\| [ x, y ] \| \leqslant \| x \| \| y \|
$$

当 $x, y$ 属于 $\mathfrak{g}$ 时成立。令 $\Theta$ 表示所有 $x \in \mathfrak{g}$ 中满足 $\| x \| < \frac{1}{3} \log \frac{3}{2}$ 者所成的集合。对于 $x, y$ 属于 $\Theta$，有 $h(x, y) \in \Theta$，参见~第 2 号。

**(a)** 记 $f(\mathrm{T}) = (1 - \varepsilon^{-\mathrm{T}}) / \mathrm{T}$，$g(\mathrm{T}) = 1 / f(\mathrm{T})$。级数 $f$ 在整个复平面上收敛，而级数 $g$ 在半径为 $2\pi$ 的开圆盘上收敛（参见~《实变函数》，第六章，§2，第 3 号）。推出若 $z \in \Theta$，则 $f(\mathrm{ad}z)$ 和 $g(\mathrm{ad}z)$ 有定义，且它们是 $\mathcal{L}(\mathfrak{g};\mathfrak{g})$ 的元素，并互为逆元。

**(b)** 令 $\mathrm{D}_2h(x,y)$ 为 $h$ 在点 $(x,y)$（该点属于 $\Theta \times \Theta$）处的第二个偏导数（《微分与解析流形》，R，1.6.2）。它是 $\mathcal{L}(\mathfrak{g};\mathfrak{g})$ 的元素。证明

$$
\mathrm{D} _ {2} h (x, y) = g (\operatorname{ad} h (x, y)) \circ f (\operatorname{ad} y).
$$

（使用§6 的习题 3(e)，证明当 $x$、$y$ 充分接近零时该公式成立，再通过解析延拓将其推广到一般情形。）证明公式

$$
f (\operatorname{ad} h (x, y)) \circ \mathrm{D} _ {2} h (x, y) = f (\operatorname{ad} y)
$$

在形式幂级数 $\tilde{H}$ 的绝对收敛域的每一点都成立（参见~命题 1）。

## 解答

**(a)** $f(T)=(1-e^{-T})/T$ 在零点按连续值 $1$ 定义，是整函数。$g=1/f$ 最近的奇点在 $\pm2\pi i$，故在半径 $2\pi$ 内有收敛的泰勒级数。因 $\|\operatorname{ad} z\|\le\|z\|$，若 $\|z\|<2\pi$ 就可在完备算子代数中代入幂级数；绝对收敛允许相乘，恒等式 $fg=1$ 给出两算子互为逆元。特别适用于 $z\in\Theta$。

**(b)** §6 第 3 题 (e) 比较了 $H(x,y+w)$ 关于 $w$ 的一次分量，其值为 $g(\operatorname{ad} h(x,y))f(\operatorname{ad}y)w$。在零点附近由绝对收敛可逐项微分，所以它正是 $D_2h(x,y)w$。写为
$$
f(\operatorname{ad}h(x,y))\circ D_2h(x,y)=f(\operatorname{ad}y).
$$
$f$ 为整函数，故上式的两端在 $H$ 绝对收敛的开域上都是解析的。该域由从原点出发的平衡收敛邻域组成，因而连通；或在任一点沿径向解析延拓。由解析恒等定理，上式在整个绝对收敛域成立。这一步不要求 $g$ 的泰勒级数在 $\operatorname{ad}h$ 处收敛。

题面所说 $h(x,y)\in\Theta$ 一般不成立，例如在交换李代数中 $h(x,y)=x+y$，可选同方向的两点使和超出 $\Theta$。不过对 $x,y\in\Theta$，第 2 号的主控估计给出
$$
\|h(x,y)\|\le -\log(2-e^{\|x\|+\|y\|})<\log 2<2\pi,
$$
因为 $\|x\|+\|y\|<\tfrac23\log(3/2)$。所以在 $\Theta\times\Theta$ 可用 (a) 左乘 $g(\operatorname{ad}h(x,y))$，得到题中的第一条导数公式。

---
