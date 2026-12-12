## 题面

设 t 是固定的实数 $\neq 0$ ；证明：当 s 趋于 $+\infty$ 时，

$$
| \Gamma (- s + i t) | \sim \sqrt {\frac {\pi}{2}} \left(s ^ {s + 1 / 2} e ^ {- s} \sqrt {\sinh^ {2} \pi t + \sin^ {2} \pi s}\right) ^ {- 1}
$$

（利用余元公式）。

## 解答

余元公式给出
\[
|\Gamma(-s+it)|=\frac{\pi}{|\sin(\pi(-s+it))|\ |\Gamma(1+s-it)|}.
\]
由 \(\sin(a+ib)=\sin a\cosh b+i\cos a\sinh b\) 得第一个分母为 \(\sqrt{\sin^2(\pi s)+\sinh^2(\pi t)}\)；因 \(t\ne0\)，它总为正。再对 \(z=s-it\) 用 Stirling 公式，因 \(t\) 固定，\(\log|z|=\log s+O(s^{-2})\)、\(\arg z=O(s^{-1})\)，故
\[
|\Gamma(1+s-it)|=|s-it|\,|\Gamma(s-it)|
\sim\sqrt{2\pi}\,s^{s+1/2}e^{-s}.
\]
代入即得所求渐近式。

---
