## 题面

设 $f$ 是整数 $\geqslant 1$ ，$\chi$ 是定义在 $\mathbf{Z}$ 上、取复值、且满足 $\chi(x + f) = \chi(x)$ （对每个 $x \in \mathbf{Z}$ ）的函数。若置

$$
\hat {\chi} (y) = \frac {1}{f} \sum_ {x = 0} ^ {f - 1} \chi (x) e ^ {- 2 \pi i x y / f} \quad \text { for } y \in \mathbf {Z},
$$

则有

$$
\chi (x) = \sum_ {y = 0} ^ {f - 1} \hat {\chi} (y) e ^ {- 2 \pi i x y / f} \quad \text {   for   } x \in \mathbf {Z}.
$$

由 exerc. 12 推出：对每个整数 $m \geqslant 2$ ，

$$
\sum_ {n \in \mathbf {Z} \backslash \{0 \}} \frac {\chi (n)}{n ^ {m}} = - \frac {(2 \pi i) ^ {m}}{m !} \sum_ {y = 0} ^ {f - 1} \hat {\chi} (y) \mathrm{B} _ {m} \left(\frac {y}{f}\right).
$$

例如，有

$$
1 - \frac {1}{3 ^ {3}} + \frac {1}{5 ^ {3}} - \dots + \frac {(- 1) ^ {n}}{(2 n + 1) ^ {3}} + \dots = \frac {\pi^ {3}}{3 2}.
$$

## 解答

在题给的负号正变换约定下，逆变换指数应取正号。事实上，
$$
\sum_{y=0}^{f-1}\hat\chi(y)e^{2\pi i xy/f}
=\frac1f\sum_{k=0}^{f-1}\chi(k)\sum_{y=0}^{f-1}e^{2\pi i(x-k)y/f}
=\chi(x),
$$
内和仅当 $k\equiv x\pmod f$ 时为 $f$。若逆变换也用负号，则这一步得到的是 $\chi(-x)$。

将正确的逆变换代入 $\sum_{n\ne0}\chi(n)/n^m$。因 $m\ge2$ 绝对收敛，可将有限的 $y$ 和提出，再对每个 $y$ 应用上一题的傅里叶展开，正好得到
$$
\sum_{n\ne0}\frac{\chi(n)}{n^m}
=-\frac{(2\pi i)^m}{m!}\sum_{y=0}^{f-1}\hat\chi(y) B_m(y/f).
$$

例中用周期 $4$ 的函数 $\chi(x)=\sin(\pi x/2)$，取 $m=3$。其非零系数为 $\hat\chi(1)=1/(2i)$、$\hat\chi(3)=-1/(2i)$。由 $B_3(t)=t^3-\tfrac32t^2+\tfrac12t$，算得 $B_3(1/4)=3/64$、$B_3(3/4)=-3/64$。代入得到双边和为 $\pi^3/16$。因 $\chi(-n)/(-n)^3=\chi(n)/n^3$，正半轴的交错和就是 $\pi^3/32$。

---
