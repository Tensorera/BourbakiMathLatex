## 题面

\* 设 R 为一个完备离散赋值环（AC，VI，§ 3，第 6 节），其剩余域 k 的特征为 p > 0。假设 R 的分式域的特征为 0。设 v 表示 R 的规范化赋值，m 为 R 的极大理想，R\* 为 R 的单位乘法群。对每个整数 $n \geqslant 0$ ，设 R\*(n) 为 R\* 中由满足 $v(x - 1) \geqslant n$ 的元素 x 构成的子群。 a) 设 r 为整数， $r > v(p)/(p - 1)$ 。证明级数

$$
\exp (x) = \sum_ {i = 0} ^ {+ \infty} x ^ {i} / i!
$$

对 $x \in \mathfrak{m}^r$ 收敛，并定义了从加法群 $\mathfrak{m}^r$ 到群 $\mathbf{R}^*(r)$ 上的一个同构。 b) 假设 $k$ 是一个具有 $q$ 个元素的有限域。设 $n$ 为一个整数 $\geqslant 1$ , $\mu_n$ 为元素 $x$ （ $\mathbf{R}^*$ 中）满足 $x^n = 1$ 所构成的子群。证明群 $\mu_n$ 与 $\mathbf{R}^*/(\mathbf{R}^*)^n$ 都是有限的，并且有

$$
\operatorname{Card} \left(\mathrm{R} ^ {*} / \mathrm{R} ^ {* n}\right) / \operatorname{Card} \left(\mu_ {n}\right) = q v (n).
$$

（设 $\mathcal{C}$ 为有限 $\mathbf{Z}$ -模的类组成的集合， $\varphi : \mathrm{K}(\mathcal{C}) \to \mathbf{Q}^*$ 为如下定义的同态

$$
\varphi ([ \mathrm{G} ]) = \text { Card } (\mathrm{G}) \quad \text { for } \quad \mathrm{G} \in \mathscr {C},
$$

$C^{(r)}$ 为满足如下条件的 Z-模复形： $C_{p}^{(r)} = 0$ （当 $p \neq 0, 1$ ）, $C_{0}^{(r)} = C_{1}^{(r)} = R^{*}(r)$ , $d_{1}(x) = x^{n}$ （当 $x \in R^{*}(r)$ ）。证明 $\varphi(H(C^{(r)}))$ 与 r 无关，然后使用 a)。

## 解答

a) 写 $e=v(p)$。由 $v(i!)=e\sum_{j\ge1}\lfloor i/p^j\rfloor\le e(i-1)/(p-1)$，对 $x\in\mathfrak m^r$ 有
$$
v(x^i/i!)\ge v(x)+(i-1)(r-e/(p-1)).
$$
故级数收敛，且 $\exp(x)-1$ 在 $x\ne0$ 时与 $x$ 赋值相同。收敛级数的柯西乘积给出 $\exp(x+y)=\exp x\,\exp y$，故为单射。要证满射，给 $u\in R^*(r)$，由 $x_0=0$ 起，逐次用 $t=u\exp(-x_j)-1$ 修正 $x_{j+1}=x_j+t$。因 $\exp(t)\equiv1+t$ 模下一层赋值理想，误差赋值每步至少上升一，修正量总在 $\mathfrak m^r$。由完备性和连续性，极限 $x$ 满足 $\exp x=u$。

b) 以 $U=R^*(r)$，$r$ 足够大，考虑 $R^*$、$U$ 和 $R^*/U$ 上的 $n$ 次幂同态。$R^*/U$ 有限，因为 $R/\mathfrak m^r$ 有限，故其核与余核同阶。$U$ 上经指数识别为 $\mathfrak m^r$ 上乘 $n$，核为零，余核阶为 $q^{v(n)}$。核与余核的蛇形正合列说明在 $R^*$ 上也都有限，且余核阶除以核阶等于 $q^{v(n)}$，即题中指数位置的公式。

---
