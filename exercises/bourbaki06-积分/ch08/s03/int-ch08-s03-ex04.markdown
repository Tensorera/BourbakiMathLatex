## 题面

设 $\mu$ 是 $\mathbf{R}$ 上的 Lebesgue 测度，$\nu$ 是 $[0, +\infty[$ 上的 Lebesgue 测度。设 $x_1, x_2$ 属于 $\mathbf{R}$ 。证明卷积 $((\varepsilon_{x_1} - \varepsilon_{x_2}) * \nu) * \mu$ 有定义，但 $\mu$ 与 $\nu$ 不可卷积。证明卷积 $\nu * ((\varepsilon_{x_1} - \varepsilon_{x_2}) * \mu)$ 与 $(\nu * (\varepsilon_{x_1} - \varepsilon_{x_2})) * \mu$ 都有定义，但当 $x_1 \neq x_2$ 时它们不相等。

## 解答

$\eta=\varepsilon_{x_1}-\varepsilon_{x_2}$ 满足 $\eta*\mu=0$，因为 $\mu$ 平移不变。而 $\eta*\nu$ 的密度是 $1_{[x_1,\infty)}-1_{[x_2,\infty)}$，为紧支承的有界函数（端点取值无关），其积分为 $x_2-x_1$。故 $(\eta*\nu)*\mu=(x_2-x_1)\mu$，而 $\nu*(\eta*\mu)=0$。$\nu*\eta=\eta*\nu$，所以题目两种结合顺序在 $x_1\ne x_2$ 时不同。另一方面，任取非零非负的紧支承连续 $f$，对每个 $y\ge0$ 均有 $\int f(x+y)\,dx=\int f>0$，再对 $\nu(dy)$ 积分得无穷。因此 $\mu,\nu$ 不可卷积。

---
