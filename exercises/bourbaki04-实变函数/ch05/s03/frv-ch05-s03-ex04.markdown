## 题面

a) 证明 $\frac{\sin x}{\sqrt{x}} \sim \frac{\sin x}{\sqrt{x}} \left(1 + \frac{\sin x}{\sqrt{x}}\right)$ ，但积分 $\int_{a}^{+\infty} \frac{\sin t}{\sqrt{t}} dt$ 收敛，而积分 $\int_{a}^{+\infty} \frac{\sin t}{\sqrt{t}} \left(1 + \frac{\sin t}{\sqrt{t}}\right) dt$ 为无穷。

b) 证明积分 $\int_{a}^{+\infty}\frac{\sin t}{t}dt$ 与 $\int_{a}^{+\infty}\frac{\sin^{2}t}{t^{2}}dt$ 都收敛，但 $\int_{x}^{+\infty}\frac{\sin^{2}t}{t^{2}}dt$ 相对于 $\int_{x}^{+\infty}\frac{\sin t}{t}dt$ 并非可忽略，尽管 $\sin^{2}t/t^{2}\ll\sin t/t$ 。

c) 考虑取值于 $R^{2}$ 的两个连续函数（定义在 $[1, +\infty[$ 上）：

$$
\mathbf {f}: x \mapsto \left(\frac {1}{x ^ {2}}, \frac {\sin x}{x}\right), \quad \mathbf {g}: x \mapsto \left(\frac {1}{x ^ {2}}, \frac {\sin x}{x} \left(1 + \frac {\sin x}{x}\right)\right).
$$

证明它们对 $x$ 的任何值都不为零， $\mathbf{f} \sim \mathbf{g}$ （当 $x$ 趋于 $+\infty$ 时），积分 $\int_{a}^{+\infty} \mathbf{f}(t) dt$ 与 $\int_{a}^{+\infty} \mathbf{g}(t) dt$ 收敛，但 $\int_{x}^{+\infty} \mathbf{f}(t) dt$ 不等价于 $\int_{x}^{+\infty} \mathbf{g}(t) dt$ （当 $x$ 趋于 $+\infty$ 时）。

## 解答

**a)** 令 $u=\sin x/\sqrt{x}$。差 $u(1+u)-u=u^2$ 满足 $|u^2|\le |u|/\sqrt{x}$，故等价，包括零点。$\int^\infty u$ 由 Dirichlet 判别收敛，而
$$
u^2=\frac{1-\cos 2x}{2x}
$$
的积分发散到 $+\infty$，因为余弦项的积分收敛。

**b)** 两个积分分别由 Dirichlet 判别和绝对比较收敛。两次分部积分给
$$
\int_x^\infty \frac{\sin t}{t}\,dt=\frac{\cos x}{x}+O(x^{-2}),\qquad
\int_x^\infty \frac{\sin^2t}{t^2}\,dt=\frac1{2x}+O(x^{-2}).
$$
在 $x=2n\pi$ 处，两尾积分之比趋于 $1/2$。另一方面 $|\sin^2x/x^2|\le |\sin x/x|/x$，被积函数确有可忽略关系。

**c)** 第一坐标严格正。两函数差的范数不超过 $\|\mathbf f(x)\|/x$，故等价。各坐标积分已由 b) 或直接比较收敛。尾积分之差的第二坐标为 $1/(2x)+O(x^{-2})$，而 $\mathbf f$ 的尾积分范数为 $O(1/x)$；两尾积分不等价。

---
