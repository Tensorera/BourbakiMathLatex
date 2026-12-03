## 题面

设 A 是 (I, I) 型的正且不可约的实方阵。设 $\varrho$ 是 A 的谱半径。对每个 $x \in R^{I}$ （满足 $y \succcurlyeq 0$ 且 $x \neq 0$ ），我们置

$$
\varrho^ {x} = \sup _ {i \in \mathrm{I}} \frac {(A x) _ {i}}{x _ {i}},
$$

（约定 $\varrho^x = +\infty$ ，如果存在指标 $i$ 使 $x_i = 0$ 且 $(Ax)_i \neq 0$ ）。设

$$
\varrho^{\prime} = \inf_{\substack{x\succ 0\\ x\neq 0}}\varrho^{x}.
$$

沿用与习题 12 类似的途径，证明 $\varrho'$ 是 $A$ 的一个特征值且 $\varrho' = \varrho$ 。

## 解答

对严格正 $x$，有 $Ax\le\rho^x x$。以严格正左 Perron 向量点乘得 $r\le\rho^x$。另一方面取严格正的右 Perron 向量 $z$，则 $\rho^z=r$。因此 $\rho'=r=\rho(A)$，而 $r$ 已是特征值。

---
