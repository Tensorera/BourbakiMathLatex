## 题面

设 $\mathbf{f}$ 是对 $x \geqslant 0$ 定义的规则向量函数，在点 $x = 0$ 处连续，且使得积分 $\int_{a}^{+\infty} \mathbf{f}(x) dx / x$ 对 $a > 0$ 收敛。试证：对 $a > 0$ 与 $b > 0$ ，积分 $\int_{0}^{+\infty} \frac{\mathbf{f}(ax) - \mathbf{f}(bx)}{x} dx$ 收敛且等于 $\mathbf{f}(0) \log a / b$ 。

## 解答

题面右端的对数应为 $\log(b/a)$。对于 $0<\varepsilon<R$，分别代入 $t=ax$、$t=bx$，得到
$$
\int_\varepsilon^R\frac{f(ax)-f(bx)}x\,dx
=\int_{a\varepsilon}^{b\varepsilon}\frac{f(t)}t\,dt
 +\int_{bR}^{aR}\frac{f(t)}t\,dt ,
$$
其中积分按有向区间理解。第二项由无穷远处的反常积分收敛而趋于零。第一项若把 $f(t)$ 换成 $f(0)$，误差的范数至多为
$$
|\log(b/a)|\sup_{t\in[\min(a,b)\varepsilon,\max(a,b)\varepsilon]}\|f(t)-f(0)\|,
$$
故由零点连续性趋于零。常数项即为 $f(0)\log(b/a)$。取 $f(x)=e^{-x}$ 且 $a\ne b$ 已反驳题面所印符号。

---
