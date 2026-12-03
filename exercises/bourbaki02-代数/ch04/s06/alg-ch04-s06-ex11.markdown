## 题面

在本练习中，我们假设 A 是一个域， $f(0) \neq 0$ 且 $\deg g < \deg f = p$ 。设 $\sum \alpha_{n} X^{n}$ 为有理分式 $g(X) / f(X)$ 的形式幂级数展开；对每个整数 $k \geqslant 0$，令 $H_{0}^{(k)}$ 为 IV 第 90 页练习 1 中定义的汉克尔行列式。a) 证明 $H_{0}^{(k)} = 0$ 对 $k > p$ 成立，并把 $H_{0}^{(p)}$ 作为 $\operatorname{res}(f, g)$ 的函数计算出来。

b) 在什么条件下我们有 $\mathbf{H}_0^{(p)} = \mathbf{H}_0^{(p - 1)} = \ldots = \mathbf{H}_0^{(p - r + 1)} = 0$ ？

## 解答

**a)** 写 $a_p$ 为 $f$ 的首项系数、$a_0=f(0)$。由 $f\sum_{n\ge0}\alpha_n X^n=g$ 和 $\deg g<p$，对 $n\ge p$ 有 $\sum_{i=0}^p a_i\alpha_{n-i}=0$。由于 $a_0\ne0$，Hankel 矩阵中从第 $p+1$ 列起，每列是前 $p$ 列的线性组合，所以 $H_0^{(k)}=0$ 当 $k>p$。

若 $g\ne0$，记 $q=\deg g$。先在 $f$ 的根 $r_1,\ldots,r_p$ 两两不同时计算。部分分式给出

$$
\alpha_n=\sum_i c_i r_i^{-n},\qquad
c_i=-\frac{g(r_i)}{r_i f'(r_i)}.
$$

故 $p$ 阶 Hankel 矩阵为 $V\operatorname{diag}(c_i)V^t$，其中 $V_{ji}=r_i^{-j}$（$0\le j<p$）。将其范德蒙德行列式与 $\prod f'(r_i)=(-1)^{p(p-1)/2}a_p^p\prod_{i<j}(r_i-r_j)^2$、$\prod r_i=(-1)^p a_0/a_p$ 合并，再用 $\operatorname{res}(f,g)=a_p^q\prod g(r_i)$，可得

$$
H_0^{(p)}=(-1)^{p(p-1)/2}\frac{a_p^{p-1-q}}{a_0^{2p-1}}\operatorname{res}(f,g).
$$

清去 $a_0$ 的幂后是整系数恒等式。取独立通用系数可在特征零分式域中使用上述异根计算，故恒等式可特化到任意域中的重根情形。若 $g=0$，所有正阶 Hankel 行列式显然为零。

**b)** 将 $g/f$ 约分，分母降为 $d=p-\deg\gcd(f,g)$ 阶。若 $d>0$，约分后的结式非零，由 a) 得 $H_0^{(d)}\ne0$，而所有更高阶的均为零。若 $g=0$，可取 $d=0$、$\gcd(f,0)$ 为 $f$ 的首一化，结论同样成立。因此题给的最高 $r$ 个行列式全为零，当且仅当 $\deg\gcd(f,g)\ge r$（$1\le r\le p$）。

---
