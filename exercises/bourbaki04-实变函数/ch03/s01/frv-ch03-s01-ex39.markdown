## 题面

设 $m$ 是 $[0, +\infty[$ 上的一个凸函数，满足 $m(0) = 0$ ，并设 $p$ 是满足 $-1 < p < +\infty$ 的数。试证：积分 $\int_0^{+\infty} x^p \exp(-m_r'(x)) dx$ 收敛，积分 $\int_0^{+\infty} x^p \exp(-m(x)/x) dx$ 也收敛，并且

$$
\int_ {0} ^ {+ \infty} x ^ {p} \exp (- m (x) / x) d x \leqslant e ^ {p + 1} \int_ {0} ^ {+ \infty} x ^ {p} \exp (- m _ {r} ^ {\prime} (x)) d x.
$$

（对 $k > 1$ 与 $A > 0$ ，注意 $m(kx) \geqslant m(x) + (k - 1)x m_r'(x)$ ，并由此推出不等式

$$
k ^ {- p - 1} \int_ {0} ^ {k A} x ^ {p} \exp (- m (x) / x) d x \leqslant \int_ {0} ^ {A} x ^ {p} \exp \left(- \frac {m (x)}{k x} - \frac {k - 1}{k} m _ {r} ^ {\prime} (x)\right) d x.
$$

利用赫尔德不等式（III, p.~115, exerc. 3）估计第二个积分，然后让 A 趋于 $+\infty$ 并让 $k$ 趋于 1。）

## 解答

原假设不能保证两个积分收敛，例如 $m=0$ 时二者都是 $\int_0^\infty x^p\,dx$。自然的收敛假设是右端积分有限，同时要求 $m$ 在 $0$ 处右连续。若端点处不要求连续，取 $m(0)=0$、$m(x)=x^2-1$（$x>0$），则 $m$ 在半轴仍凸，但右端积分 $\int_0^\infty x^p e^{-2x}\,dx$ 有限，左端却因 $e^{1/x-x}$ 在零附近发散。

在右连续的条件下，令 $d(t)=m_r'(t)$（$t>0$）。凸函数在内部的紧区间上有 $m(x)-m(\varepsilon)=\int_\varepsilon^x d(t)\,dt$。令 $\varepsilon\downarrow0$，由右连续及 $d$ 的单调性，得 $\int_0^x d(t)\,dt=m(x)$。固定 $x>0$，对 $0<t<x$ 上的均匀测度应用指数函数的 Jensen 不等式，利用 $\int_0^x\log t\,dt=x(\log x-1)$，得到
$$
x^{p+1}e^{-(p+1)}e^{-m(x)/x}
=\exp\!\left(\frac1x\int_0^x\log(t^{p+1}e^{-d(t)})\,dt\right)
\le\frac1x\int_0^x t^{p+1}e^{-d(t)}\,dt.
$$
除以 $x$ 再积分。因右端被积函数非负，可交换积分顺序，并用 $\int_t^\infty x^{-2}\,dx=1/t$。于是
$$
\int_0^\infty x^pe^{-m(x)/x}\,dx
\le e^{p+1}\int_0^\infty t^pe^{-d(t)}\,dt .
$$
这给出所印的估计，并在右端有限时证明左端收敛。

---
