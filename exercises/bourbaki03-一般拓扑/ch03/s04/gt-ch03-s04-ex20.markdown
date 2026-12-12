## 题面

\* 设 $\varphi$ 是典范同态 $\mathbf{R} \to \mathbf{T}$ ，$\theta$ 是一个无理数。用下列律在拓扑空间 $\mathbf{R}^2 \times \mathbf{T}^2$ 上定义一个群结构

$$
\begin{array}{l} \left(x _ {1}, x _ {2}, t _ {1}, t _ {2}\right) \left(x _ {1} ^ {\prime}, x _ {2} ^ {\prime}, t _ {1} ^ {\prime}, t _ {2} ^ {\prime}\right) \\ = \left(x _ {1} + x _ {1} ^ {\prime}, x _ {2} + x _ {2} ^ {\prime}, t _ {1} + t _ {1} ^ {\prime} + \varphi \left(x _ {2} x _ {1} ^ {\prime}\right), t _ {2} + t _ {2} ^ {\prime} + \varphi \left(\theta x _ {2} x _ {1} ^ {\prime}\right)\right). \end{array}
$$

于是 G 成为一个局部紧拓扑群（甚至是李群）。试证 G 的换位子群不是闭的。 *

## 解答

记 $\psi(t)=(\varphi(t),\varphi(\theta t))$，把元素写为 $(x,z)\in\mathbb R^2\times\mathbb T^2$。题给乘积是
$$
(x,z)(y,w)=(x+y,z+w+\psi(x_2y_1)).
$$
双线性给出 $x_2y_1+(x_2+y_2)v_1=y_2v_1+x_2(y_1+v_1)$，故满足结合律。单位元为 $(0,0)$，逆元为 $(-x,-z+\psi(x_2x_1))$，两运算连续。因底空间局部紧，得局部紧拓扑群。

$\{0\}\times\mathbb T^2$ 中心。由乘法公式，取换位子 $aba^{-1}b^{-1}$ 的中央坐标为 $\psi(x_2y_1-y_2x_1)$，实坐标为 $0$。这个实数可取遍 $\mathbb R$（例如取 $x=(0,t)$、$y=(1,0)$），因此换位子群恰为 $\{0\}\times\psi(\mathbb R)$。由 §2 习题 29，$\psi(\mathbb R)$ 在 $\mathbb T^2$ 中稠密却不等于全体，故换位子群不闭。

---
