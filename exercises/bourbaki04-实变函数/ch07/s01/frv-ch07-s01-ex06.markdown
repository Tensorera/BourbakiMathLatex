## 题面

设 $\psi(x) = \Gamma'(x)/\Gamma(x)$ ；对每个整数 $q > 1$ 与每个整数 $k$ （使 $1 \leqslant k \leqslant q - 1$ ），建立公式

$$
\sum_ {p = 1} ^ {q} \psi \left(\frac {p}{q}\right) \exp \left(\frac {2 p k \pi i}{q}\right) = - q \sum_ {n = 1} ^ {\infty} \frac {1}{n} \exp \left(\frac {2 n k \pi i}{q}\right) = q \log \left(1 - \exp \frac {2 k \pi i}{q}\right).
$$

（利用 VII, p.~307 的公式 (9)。）

## 解答

记 \(\zeta=e^{2\pi i k/q}\ne1\)。由对数导数展开，
\[
\psi(x)=-\gamma+\sum_{m=0}^\infty\left(\frac1{m+1}-\frac1{m+x}\right).
\]
将这一展开在各 \(p/q\) 代入，先把 \(m\) 截至 \(N-1\) 并对 \(p\) 求和。由于 \(\sum_{p=1}^q\zeta^p=0\)，常数及 \(1/(m+1)\) 项消失，剩下
\[
-q\sum_{m=0}^{N-1}\sum_{p=1}^q \frac{\zeta^{mq+p}}{mq+p}
=-q\sum_{n=1}^{Nq}\frac{\zeta^n}{n}.
\]
令 \(N\to\infty\) 即得第一式，级数由 Dirichlet 判别法收敛。对 \(0<r<1\)，\(-\sum_{n\ge1}(r\zeta)^n/n=\log(1-r\zeta)\)。用 Abel 极限定理令 \(r\uparrow1\)，得所给第二式。对数取连续于该线段、在 \(r=0\) 为零的分支，也就是主值，因为 \(\operatorname{Re}(1-r\zeta)>0\)。

---
