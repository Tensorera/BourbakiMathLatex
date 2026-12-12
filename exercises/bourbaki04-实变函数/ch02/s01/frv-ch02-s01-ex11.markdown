## 题面

在与习题 10 相同的假设下，证明：对每个 $\varepsilon > 0$，存在一个数 $\rho > 0$，使得把 $[a, b]$ 分成区间 $[x_i, x_{i+1}]$（长度 $\leqslant \rho$，$0 \leqslant i \leqslant n-1$）的每个分割，有

$$
\left\| \int_ {a} ^ {b} [ \mathbf {f} (t). \mathbf {g} (t) ] d t - \sum_ {i = 0} ^ {n - 1} [ \mathbf {f} (u _ {i}). \mathbf {g} (v _ {i}) ] (x _ {i + 1} - x _ {i}) \right\| \leqslant \varepsilon
$$

对每个指标 i，不论点 $u_{i}$、$v_{i}$（取自 $[x_{i}, x_{i+1}]$）如何选取（化为 f 与 g 都是阶梯函数的情形）。

## 解答

设 \(\|[x,y]\|\le C\|x\|\|y\|\)。用阶梯函数 \(s,r\) 分别一致逼近 \(f|_{[a,b]},g|_{[a,b]}\)。双线性估计
\[
\|[f(u),g(v)]-[s(u),r(v)]\|
\le C\bigl(\|f-s\|_\infty\|g\|_\infty
+\|s\|_\infty\|g-r\|_\infty\bigr)
\]
对所有 \(u,v\) 同时成立。所以积分和任意带点求和的误差都至多为右边乘 \(b-a\)，可预先令两项之和小于 \(\varepsilon/2\)。

令 \(m\) 为 \(s,r\) 的分点总数，包括各端点。闭分割小区间中没有分点时，两函数都恒定，该项与积分相同；含分点的小区间数至多为 \(2m\)，总误差不超过 \(4m C\|s\|_\infty\|r\|_\infty\rho\)。取 \(\rho\) 充分小，所得估计与 \(u_i,v_i\) 的选择无关。

---
