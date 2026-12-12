## 题面

设 $x_{n}$ 是方程 $\Gamma'(x) = 0$ 在区间 $] - n, -n + 1[$ 中的根。证明

$$
x _ {n} = - n + \frac {1}{\log n} + O \left(\frac {1}{(\log n) ^ {2}}\right)
$$

（利用余元公式与 VII, p.~316 的公式 (5)）。由此推出

$$
\Gamma (x _ {n}) \sim \frac {(- 1) ^ {n}}{\sqrt {2 \pi}} n ^ {- n - 1 / 2} e ^ {n + 1} \log n.
$$

## 解答

记 \(\psi=\Gamma'/\Gamma\)。对每个 \(n\ge1\)，令 \(x=-n+\delta\)，\(0<\delta<1\)。对余元公式求对数导数，给出
\[
\psi(x)=\psi(n+1-\delta)-\pi\cot(\pi\delta).
\]
在该区间两端，右边分别趋于 \(-\infty,+\infty\)。且由对数导数级数逐项求导有 \(\psi'(x)=\sum_{j\ge0}(x+j)^{-2}>0\)；故恰有一根。其 \(\delta=\delta_n\) 满足 \(\pi\cot(\pi\delta_n)=\psi(n+1-\delta_n)\)。右边由正轴 Stirling 展开一致等于 \(\log n+O(1/n)\)，所以 \(\delta_n\to0\)。由 \(\pi\cot(\pi\delta_n)=1/\delta_n+O(\delta_n)\) 得
\[
\delta_n=\frac1{\log n}+O((\log n)^{-2}).
\]

再由余元公式，
\[
\Gamma(x_n)=\frac{(-1)^n\pi}{\sin(\pi\delta_n)\Gamma(n+1-\delta_n)} .
\]
在 \([n+1-\delta_n,n+1]\) 积分 \(\psi(u)=\log n+O(n^{-1})\) 得
\(\Gamma(n+1-\delta_n)/\Gamma(n+1)=\exp(-\delta_n\log n+o(1))\to e^{-1}\)。
同时 \(\pi/\sin(\pi\delta_n)\sim\log n\)。最后代入 \(\Gamma(n+1)\sim\sqrt{2\pi}n^{n+1/2}e^{-n}\)，得到所给第二式。

---
