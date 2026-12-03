## 题面

设 $\Phi(t, u, v)$ 是在 $0 \leqslant t \leqslant 1$、$u \geqslant 0$、$v \geqslant 0$ 上有限且连续的数值函数。对每个数值函数 $f \geqslant 0$（定义在 I = [0,1] 上、关于 Lebesgue 测度可测），用 $f^*$ 表示 $f$ 的递减重排（习题 29）。为使对每对函数 $f \geqslant 0$、$g \geqslant 0$（在 I 上（关于 Lebesgue 测度）可测且有界），都有

$$
\int_ {0} ^ {1} \Phi (t, f (t), g (t)) d t \leqslant \int_ {0} ^ {1} \Phi (t, f ^ {*} (t), g ^ {*} (t)) d t,\tag{1}
$$

必要且充分的是函数 $\Phi$ 满足以下三个条件：

$$
\Phi (t, u + h, v + h) - \Phi (t, u + h, v) - \Phi (t, u, v + h) + \Phi (t, u, v) \geqslant 0\tag{2}
$$

对一切 $t \in I, u \geqslant 0, v \geqslant 0$ 以及 $h \geqslant 0$ ；

$$
\begin{array}{r l} \int_ {0} ^ {\delta} & (\Phi (a + \delta + t, u, v) - \Phi (a + \delta + t, u + h, v) \\ & + \Phi (a + t, u + h, v) - \Phi (a + t, u, v)) d t \geqslant 0 \end{array}\tag{3}
$$

以及

$$
\begin{array}{l} \int_ {0} ^ {\delta} \big (\Phi (a + \delta + t, u, v) - \Phi (a + \delta + t, u, v + h) \\ \qquad \qquad \qquad + \Phi (a + t, u, v + h) - \Phi (a + t, u, v) \big) d t \geqslant 0 \end{array}\tag{4}
$$

对一切 $a, h, \delta$（满足 $0 \leqslant a \leqslant 1 - 2\delta$）以及 $h \geqslant 0$。

（为证 (3) 与 (4) 是必要的，取适当的阶梯函数作为 $f$ 与 $g$；再由 (3) 与 (4) 推出 (2)。为证这些条件是充分的，首先利用 $\Phi$ 的连续性由 (2) 推出

$$
\Phi (t, u + h, v + k) - \Phi (t, u + h, v) - \Phi (t, u, v + k) + \Phi (t, u, v) \geqslant 0\tag{5}
$$

对一切 $t \in \mathrm{I}$、$u \geqslant 0$、$v \geqslant 0$、$h \geqslant 0$、$k \geqslant 0$。然后利用 (3) 与 (4)，对 $f$ 与 $g$ 为间断点（在 $\mathrm{I}$ 中）形如 $r / n$（$0 \leqslant r \leqslant n$）的阶梯函数证明 (1)，方法是依次比较下列积分

$$
\int_ {0} ^ {1} \Phi (t, f _ {i} (t), g _ {i} (t)) d t
$$

以及

$$
\int_ {0} ^ {1} \Phi (t, f _ {j} (t), g _ {j} (t)) d t,
$$

其中 $f_{i}$ 与 $g_{i}$ 同 $f_{j}$ 与 $g_{j}$ 只在两个相邻区间 $[(r - 1) / n, r / n]$ 与 $[r / n, (r + 1) / n]$ 上不同。最后，以适当的方式取极限，以便在一般情形证明 (1)。）

若 $\Phi$ 二次连续可微，则条件 (2)、(3) 与 (4) 分别等价于

$$
\frac {\partial^ {2} \Phi}{\partial u \partial v} \geqslant 0, \quad \frac {\partial^ {2} \Phi}{\partial t \partial u} \leqslant 0, \quad \frac {\partial^ {2} \Phi}{\partial t \partial v} \leqslant 0.
$$

把上述结果推广到任意多个变量的函数 $\Phi(t, u_1, \ldots, u_m)$。

## 解答

---
