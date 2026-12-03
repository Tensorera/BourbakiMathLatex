## 题面

设 I 是 R 中任意一个区间，A 是一个集合，g 是定义在 $I \times A$ 上的有限实函数，使得对每个 $\alpha \in A$ ，映射 $t \mapsto g(t, \alpha)$ 在 I 上递减且 $\geqslant 0$ ；再假设存在一个与 $\alpha$ 无关的数 M，使得 $g(t, \alpha) \leqslant M$ 在 $I \times A$ 上成立 。

a) 试证：若 $\mathbf{f}$ 是 I 上的规则函数，且积分 $\int_{\mathrm{I}} \mathbf{f}(t) dt$ 收敛，则积分 $\int_{\mathrm{I}} \mathbf{f}(t) g(t, \alpha) dt$ 对 $\alpha \in \mathrm{A}$ 一致收敛（利用第二中值定理；cf.~II, p.~82, exerc. 16）。

b) 设 I = [a, +∞] ，并且当 t 趋于 +∞ 时 $g(t, \alpha)$ （对 $\alpha \in A$ ）一致地趋于 0。试证：若 f 是 I 上的规则函数，且存在数 k > 0 使得对含于 I 的每个紧区间 J 都有 $\left\|\int_{J} \mathbf{f}(t) dt\right\| \leqslant k$ ，则积分 $\int_{I} \mathbf{f}(t) g(t, \alpha) dt$ 对 $\alpha \in A$ 一致收敛（同样的方法）。

c) 设 $I = [a, +\infty[$ 其中 a > 0，$A = [0, +\infty[,$ 并且 $g(t, \alpha) = \varphi(\alpha t)$ ，其中 $\varphi$ 是 A 上的凸递减函数且 $\geqslant 0$ ，当 x 趋于 $+\infty$ 时趋于 0，并且满足 $\varphi(0) = 1$ 。再设 $f = h''$ ，其中 h 是 $[a, +\infty[,$ 上的二次可导函数，且它连同 $h'$ 一起在该区间上有界。于是积分 $\int_{a}^{+\infty} f(t) \varphi(\alpha t) dt$ 对 $\alpha > 0$ 收敛；试证当 $\alpha$ 趋于 0 时，它趋于 $-\mathbf{h}'(a)$ （分部积分并利用第二中值定理）。

\* $d$ ) 取 $\varphi (x) = e^{-cx}$ ，其中 $c > 0$ ；取 $a = 1$ ，并且对 $f$ 取复值函数 $t\mapsto e^{i\log t} / t$ ，它是 I 上某个有界函数的导函数；试证：适当选取 $c$ 后，积分 $\int_{1}^{+\infty}e^{-\alpha ct}\frac{e^{i\log t}}{t} dt$ （它对 $\alpha >0$ 绝对收敛）当 $\alpha$ 趋于 0 时不趋于任何极限（分部积分之后作变量替换 $\alpha t = u$ ；利用拉普拉斯变换理论可以看出，$\int_0^{+\infty}e^{-cu + i\log u}du$ 对某些 $c > 0$ 不为零。）*

## 解答

---
