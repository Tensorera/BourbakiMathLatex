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

---
