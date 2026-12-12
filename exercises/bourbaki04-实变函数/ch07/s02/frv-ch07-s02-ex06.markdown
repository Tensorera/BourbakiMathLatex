## 题面

设 $V_{n}$ 是范德蒙德行列式 $\mathrm{V}(1,2,\dots,n)$ （Alg., III, p.~532）。证明

$$
\log V _ {n} = \frac {n ^ {2}}{2} \log n - \frac {3 n ^ {2}}{4} + \left(\frac {1}{2} \log 2 \pi - \frac {1}{4}\right) n - \frac {1}{12} \log n + k + O \left(\frac {1}{n}\right)
$$

其中 k 是常数。

## 解答

Vandermonde 乘积给出 \(V_n=\prod_{j=1}^{n-1}j^{\,n-j}\)，从而
\[
\log V_n=n\log(n!)-\sum_{j=1}^n j\log j .
\]
对 \(f(x)=x\log x\) 在 \([1,n]\) 用 Euler–Maclaurin 公式，积分项、端点项和一阶导数项分别贡献
\[
\tfrac12n^2\log n-\tfrac14 n^2+\tfrac14,\qquad
\tfrac12n\log n,\qquad \tfrac1{12}\log n .
\]
保留到三阶导数项后，其所含的 \(n\) 端值为 \(O(n^{-2})\)。余项的被积函数为有界周期 Bernoulli 函数乘 \(f^{(4)}(x)=2x^{-3}\)，故趋于有限常数，尾部误差为 \(O(n^{-2})\)。因此
\[
\sum_{j=1}^n j\log j
=(\tfrac12 n^2+\tfrac12 n+\tfrac1{12})\log n-\tfrac14 n^2+C+O(n^{-2}).
\]
另一方面，由 Stirling 公式
\[
n\log(n!)=(n^2+\tfrac12 n)\log n-n^2+
\tfrac12 n\log(2\pi)+\tfrac1{12}+O(n^{-2}).
\]
相减得到
\[
\log V_n=\tfrac12 n^2\log n-\tfrac34 n^2+
\tfrac12 n\log(2\pi)-\tfrac1{12}\log n+k+O(n^{-2}).
\]
所以题面 \(n\) 的系数多出 \(-1/4\)，该项无法吸收入常数或所给余项。

---
