## 题面

若 $I_{m,n}$ 是 $\sin^{m}x\cos^{n}x$ 的一个原函数（m 与 n 为任意实数），试证

$$
\mathrm{I} _ {m + 2, n} = - \frac {\sin^ {m + 1} x \cos^ {n + 1} x}{m + n + 2} + \frac {m + 1}{m + n + 2} \mathrm{I} _ {m, n}
$$

是 $\sin^{m+2}x\cos^{n}x$ 的一个原函数（当 $m+n+2\neq0$ 时）。

借助这个公式重新得到 III, p.~100 的公式 (29) ，并证明公式

$$
\int_ {0} ^ {\pi / 2} \sin^ {2 n + 1} x d x = \frac {2 . 4 . 6 \dots 2 n}{1 . 3 . 5 \dots (2 n + 1)} \quad (n \text {   an   integer   } \geqslant 0).
$$

## 解答

在所用实幂有定义的区间上，
$$
D(\sin^{m+1}x\cos^{n+1}x)
=(m+1)\sin^mx\cos^nx-(m+n+2)\sin^{m+2}x\cos^nx,
$$
其中用到了 $\cos^2x=1-\sin^2x$。解出末项并积分，就是所求原函数公式。

记 $J_k=\int_0^{\pi/2}\sin^k x\,dx$。令第二个指数为 $0$、第一个指数为 $k-2$（$k\ge2$）；两端的边界项消失，故 $J_k=(k-1)J_{k-2}/k$。以 $J_0=\pi/2$、$J_1=1$ 为初值，迭代得
$$
J_{2n}=\frac\pi2\,\frac{1\cdot3\cdots(2n-1)}{2\cdot4\cdots 2n}
=\frac\pi2\,\frac{(2n)!}{2^{2n}(n!)^2},
\qquad
J_{2n+1}=\frac{2\cdot4\cdots 2n}{1\cdot3\cdots(2n+1)}.
$$

---
