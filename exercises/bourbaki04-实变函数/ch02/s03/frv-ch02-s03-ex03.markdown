## 题面

设 $f(x, \alpha) = 1 / \sqrt{1 - 2\alpha x + \alpha^2}$ （ $-1 < x < +1$ ，$\alpha \in \mathbf{R}$ ）；试证函数 $g(\alpha) = \int_{-1}^{+1} dx / \sqrt{1 - 2\alpha x + \alpha^2}$ 在 $\mathbf{R}$ 上连续，但在 $\alpha = 1$ 与 $\alpha = -1$ 处没有导数；试证 $f_{\alpha}'(x, \alpha)$ 对一切 $\alpha \in \mathbf{R}$ 以及对 $x \in I = ] - 1, +1[$ 都存在，且在 $I \times R$ 上连续，并且积分 $\int_{-1}^{+1} f_{\alpha}'(x, \alpha) dx$ 对一切 $\alpha \in R$ 都存在，但要注意该积分在点 $\alpha = 1$ 或点 $\alpha = -1$ 的邻域内不是一致收敛的。

## 解答

当 \(\alpha\ne0\) 时直接积分给出
\[
g(\alpha)=\frac{|1+\alpha|-|1-\alpha|}{\alpha}
=\begin{cases}2,&|\alpha|\le1,\\2/|\alpha|,&|\alpha|>1.\end{cases}
\]
\(\alpha=0\) 直接积分也为 \(2\)。因此 \(g\) 连续，在 \(\pm1\) 两侧导数不同。

在 \(-1<x<1\)，
\[
\partial_\alpha f(x,\alpha)=\frac{x-\alpha}{(1-2\alpha x+\alpha^2)^{3/2}},
\]
分母为 \(((x-\alpha)^2+1-x^2)^{3/2}>0\)，故联合连续。若 \(\alpha\ne\pm1\)，积分在两个端点都无奇性，且局部可在积分号下求导。若 \(\alpha=1\)，被积函数为 \(-2^{-3/2}(1-x)^{-1/2}\)，积分为 \(-1\)；\(\alpha=-1\) 时由对称性为 \(1\)。于是积分值作为 \(\alpha\) 的函数在 \(\pm1\) 均不连续（在外侧和内侧的极限已是 \(g'\) 的不同极限）。紧 \(x\) 区间上的积分是 \(\alpha\) 的连续函数，故整区间的反常积分在任一这样的邻域都不能一致收敛。

---
