## 题面

建立公式

$$
\tan z = \sum_ {n = 1} ^ {\infty} (- 1) ^ {n - 1} 2 ^ {2 n} (2 ^ {2 n} - 1) b _ {2 n} \frac {z ^ {2 n - 1}}{(2 n) !}
$$

$$
\frac {1}{\sin z} = \frac {1}{z} + \sum_ {n = 1} ^ {\infty} (- 1) ^ {n - 1} 2 (2 ^ {2 n - 1} - 1) b _ {2 n} \frac {z ^ {2 n - 1}}{(2 n) !}
$$

其中右端的级数绝对收敛，第一个对 $|z| < \frac{\pi}{2}$ ，第二个对 $|z| < \pi$ （把 $\tan z$ 与 $1/\sin 2z$ 表成 $\cot z$ 与 $\cot 2z$ 的线性组合）。由此推出数 $\frac{2^{2n}(2^{2n}-1)}{2n} b_{2n}$ 都是整数。（利用下述引理：若在两个绝对收敛级数 $\sum_{n=0}^{\infty} \alpha_n \frac{z^n}{n!}$ 、$\sum_{n=0}^{\infty} \beta_n \frac{z^n}{n!}$ 中系数 $\alpha_n$ 与 $\beta_n$ 都是整数，则在写成 $\sum_{n=0}^{\infty} \gamma_n \frac{z^n}{n!}$ 形式的乘积中，诸 $\gamma_n$ 都是整数。）

## 解答

由伯努利数生成式 $t/(e^t-1)=\sum_{n\ge0}b_nt^n/n!$，以及 $b_1=-1/2$、$b_{2n-1}=0$（$n>1$），对 $0<|z|<\pi$ 有
$$
\cot z=i\left(1+\frac2{e^{2iz}-1}\right)
=\frac1z+\sum_{n\ge1}(-1)^n2^{2n}b_{2n}\frac{z^{2n-1}}{(2n)!}.
$$
收敛半径来自生成函数最近的非零极点 $\pm2\pi i$。由加倍公式，
$\tan z=\cot z-2\cot(2z)$，$1/\sin z=\cot(z/2)-\cot z$。逐项相减就得到题中的两个展开，绝对收敛域分别为 $|z|<\pi/2$ 和 $0<|z|<\pi$（第二式去掉其主部 $1/z$ 后也在零点收敛）。

指数型级数的乘积系数为 $\gamma_n=\sum_{k=0}^n\binom nk\alpha_k\beta_{n-k}$，故若两组系数是整数，乘积系数也是整数。将 $\tan z=\sum_{n\ge0}t_n z^n/n!$ 代入 $(\tan z)'=1+(\tan z)^2$，以 $t_0=0$ 为初值，由这一乘积公式归纳可知所有 $t_n$ 是整数。特别地，
$$
t_{2n-1}=(-1)^{n-1}\frac{2^{2n}(2^{2n}-1)}{2n}\,b_{2n},
$$
得到所求整数性。

---
