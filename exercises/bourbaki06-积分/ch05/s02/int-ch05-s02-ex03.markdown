## 题面

设 $\mathbf{T}$ 是紧区间 $[0,1]$ （$\mathbf{R}$ 的紧区间）；对每个整数 $n > 0$ ，设 $\lambda_{n}$ 是测度

$$
f \mapsto \frac {1}{n} \int_ {0} ^ {1} f (x) \sin 2 n \pi x d x
$$

（T 上的）。证明：在赋有淡拓扑（或拟强拓扑（Ch. III, §1, 习题 8））的空间 $\mathcal{M}(\mathrm{T})$ 中，测度序列 $(\lambda_n)$ 可和，但序列 $(|\lambda_n|)$ 不可和。（注意若 $\alpha_n = n \cdot \lambda_n(f)$ 则 $\sum_{n} \alpha_n^2 < +\infty$ ，这要利用 Bessel 不等式，再由 Cauchy-Schwarz 不等式由此推出 $\sum_{n} |\lambda_n(f)| < +\infty$ 。）

## 解答

令 \(a_n(f)=\int_0^1 f(x)\sin(2\pi nx)\,dx\)。正弦函数的 \(L^2\) 正交性与 Bessel 不等式给出 \(\sum_n|a_n(f)|^2\le\|f\|_2^2/2\)。因此对任意有限 \(J\subset\{n>N\}\)，
\[
 \left|\sum_{n\in J}\lambda_n(f)\right|
 \le \left(\sum_{n>N}n^{-2}\right)^{1/2}\frac{\|f\|_\infty}{\sqrt2}.
\]
这不仅说明第 2 题的绝对收敛条件，也给出总变差范数中的有限尾和统一趋零。在紧 \(T\) 上拟强拓扑就是总变差范数拓扑，并且该测度空间完备，故族也在拟强拓扑可求和。其和也可由 \(L^2\) 中收敛的密度级数 \(\sum_n n^{-1}\sin(2\pi n x)\) 给出。

另一方面
\[
 |\lambda_n|(1)=n^{-1}\int_0^1|\sin(2\pi n x)|\,dx=\frac{2}{\pi n}.
\]
这些正数的和发散，故变差测度族连在淡拓扑也不可求和。

---
