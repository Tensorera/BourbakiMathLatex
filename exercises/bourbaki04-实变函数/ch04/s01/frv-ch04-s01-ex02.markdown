## 题面

给定两个数 $b > 0$ 、$M > 0$ 以及任意一个数 $\varepsilon > 0$ ，给出一个数量微分方程 $x' = g(x)$ 的例子，使得 $|g(x)| \leqslant M$ （对 $|x| \leqslant b$ ），并且它有一个积分 $x = u(t)$ ，该积分在区间 $] - b/M - \varepsilon, b/M + \varepsilon[$ 上连续，但在点 $x = \frac{b}{M} + \varepsilon$ 处没有有限极限（这样定义 $g$ ：使所考虑的积分在 $] - b/M - \varepsilon, b/M + \varepsilon[$ 上有连续导数，且该导数等于常数 $M$ 于 $] - b/M, b/M[$ 上）。

## 解答

令 $T=b/M+\varepsilon$，并取连续正函数
$$
g(x)=M+\frac{\pi^2}{4M\varepsilon^2}(x-b)_+^2 .
$$
对 $t\le b/M$ 取 $u(t)=Mt$；对 $b/M<t<T$ 取
$$
u(t)=b+\frac{2M\varepsilon}{\pi}\tan\!\left(\frac{\pi(t-b/M)}{2\varepsilon}\right).
$$
在连接点两个导数均为 $M$。右段求导给出 $u'=M\sec^2(\pi(t-b/M)/(2\varepsilon))=g(u)$。所以 $u$ 在题给区间上为严格积分，$g$ 在 $[-b,b]$ 上恒等于 $M$，且 $u(t)\to+\infty$ 当 $t\uparrow T$。题面中极限点的自变量应为 $t$。

---
