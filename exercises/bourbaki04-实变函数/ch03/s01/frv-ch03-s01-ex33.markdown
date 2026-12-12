## 题面

a) 计算积分

$$
\int_ {0} ^ {1} \left(1 - x ^ {2}\right) ^ {n} d x, \quad \int_ {0} ^ {+ \infty} \frac {d x}{\left(1 + x ^ {2}\right) ^ {n}}
$$

其中 n 是整数 > 0 ，借助习题 31 。

b) 试证：

$$
\begin{array}{l l} 1 - x ^ {2} \leqslant e ^ {- x ^ {2}} & \text { for } 0 \leqslant x \leqslant 1 \\ e ^ {- x ^ {2}} \leqslant \frac {1}{1 + x ^ {2}} & \text { for } x \geqslant 0. \end{array}
$$

c) 由 $a$ 与 $b$ ) 以及沃利斯公式（习题 32）推出

$$
\int_ {0} ^ {+ \infty} e ^ {- x ^ {2}} d x = \frac {\sqrt {\pi}}{2}.
$$

## 解答

a) 在第一积分中取 $x=\cos t$，在第二积分中取 $x=\tan t$。所得分别为上一题中的 $J_{2n+1}$ 与 $J_{2n-2}$，即
$$
I_n=\frac{2\cdot4\cdots 2n}{1\cdot3\cdots(2n+1)},\qquad
K_n=\frac\pi2\,\frac{1\cdot3\cdots(2n-3)}{2\cdot4\cdots(2n-2)}.
$$
$n=1$ 时第二式的乘积为空，值为 $\pi/2$。

b) 指数函数在零点的切线给出 $e^u\ge1+u$。令 $u=-x^2$ 得第一式；令 $u=x^2$ 再取倒数得第二式。

c) 将 b) 中的不等式取 $n$ 次幂并积分，再代入 $t=\sqrt n\,x$，得到
$$
\sqrt n\,I_n\le\int_0^\infty e^{-t^2}\,dt\le\sqrt n\,K_n.
$$
用第 32 题的 $P_n/\sqrt n\to\sqrt\pi$，且 $I_n=P_n/(2n+1)$、$K_n=\pi/(2P_{n-1})$，可见两端均趋向 $\sqrt\pi/2$。

---
