## 题面

设 X 是局部紧拓扑空间，$\mu$ 是 X 上的一个正测度，$Y \subset X$ 是局部 $\mu$ -可忽略的子集。设 N 是 $X \times Y$ 的特征函数。

**a)** 我们有

$$
\int_ {X \times X} ^ {*} | N (x, y) f (x) g (y) | d (\mu \otimes \mu) (x, y) = 0
$$

对 $f, g \in \mathrm{L}^2(\mathrm{X}, \mu)$ 成立。

**b)** 若 $f \in \mathrm{L}^{2}(\mathrm{X}, \mu) - \mathrm{L}^{1}(\mathrm{X}, \mu)$，则由 $y \in X$ 中使 $x \mapsto \mathrm{N}(x, y)f(x)$ 为 $\mu$ -可积的那些 y 组成的集合与 Y 重合。

## 解答

**a)** 简记 $H(x,y)=|f(x)g(y)|\mathbf1_Y(y)$。因 $f,g\in L^2$，可在 $L^2$ 中分别用紧支撑函数 $f_n,g_n$ 逼近它们。记 $K_n=\operatorname{supp}f_n$、$L_n=\operatorname{supp}g_n$。由 $Y$ 局部零测，$L_n\cap Y$ 为零测集，故 $K_n\times(L_n\cap Y)$ 对乘积测度零测（可用第二因子中的零测集和 $\mu(K_n)<\infty$，或直接用乘积测度）。因此 $N(f_n\otimes g_n)$ 的绝对值上积分为零。

在 $L^2(\mu\otimes\mu)$ 中，
$$
\|f\otimes g-f_n\otimes g_n\|_2
\le\|f-f_n\|_2\|g\|_2+\|f_n\|_2\|g-g_n\|_2\to0
$$
（由乘积积分公式），故 $N(f\otimes g)$ 的 $L^2$ 上范数为零，因而几乎处处为零，绝对值上积分也为零。

**b)** 题面漏了补集。若 $y\notin Y$，截面恒为零，故可积；若 $y\in Y$，截面就是 $f$，由假设不可积。因此所问的集合是 $X\setminus Y$。

---
