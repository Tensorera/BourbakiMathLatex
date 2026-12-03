## 题面

¶ 设 $f$ 是定义在开区间 $\mathrm{I}\subset \mathbf{R}$ 上的实函数，使得对任意一组三点 $x_{1}, x_{2}, x_{3}$ （属于 I 且满足 $x_{1} < x_{2} < x_{3} < x_{1} + \pi$ ），有

$$
f \left(x _ {1}\right) \sin \left(x _ {3} - x _ {2}\right) + f \left(x _ {2}\right) \sin \left(x _ {1} - x _ {3}\right) + f \left(x _ {3}\right) \sin \left(x _ {2} - x _ {1}\right) \geqslant 0.\tag{1}
$$

试证：

a) $f$ 在 I 的每一点处连续，并且在 I 的每一点处有有限的右导数与有限的左导数；此外，

$$
f (x) \cos (x - y) - f _ {d} ^ {\prime} (x) \sin (x - y) \leqslant f (y)\tag{2}
$$

对 I 中每一对点 $x, y$ （满足 $|x - y| \leqslant \pi$ ）成立；把 $f_d'$ 换成 $f_g'$ ，(2) 也有一个类似的关系式；最后，有 $f_g'(x) \leqslant f_d'(x)$ 对每个 $x \in I$ 成立。（为证 (2) ，在 (1) 中让 $x_2$ 趋于 $x_1$ 而保持 $x_3$ 固定，从而得到 $\limsup_{x_2 \to x_1} \frac{f(x_2) - f(x_1)}{x_2 - x_1}$ 的一个上界；然后，在所得的不等式中让 $x_3$ 趋于 $x_1$ ；由此推出 $f_d'(x)$ 的存在性以及 $y > x$ 时的不等式 (2) ；对其余部分同样处理。）

b) 反之，若 (2) 对 I 中每一对点 $x, y$ （满足 $|x - y| \leqslant \pi$ ）成立，则 $f$ 在 I 上满足 (1) （考虑差 $\frac{f(x_2)}{\sin(x_3 - x_2)} - \frac{f(x_1)}{\sin(x_3 - x_1)}$ ）。

c) 若 $f$ 在 $I$ 上有二阶导数，则 (1) 等价于条件

$$
f (x) + f ^ {\prime \prime} (x) \geqslant 0\tag{3}
$$

它对每个 $x\in \mathrm{I}$ 成立。

*试解释这些结果：考虑由 $x = \frac{1}{f(t)} \cos t$ ，$y = \frac{1}{f(t)} \sin t$ 定义的平面曲线（“关于原点的凸性”）。*

## 解答

---
