## 题面

设 $f$ 是有 $2p + 1$ 阶连续导数（在区间 [0, 1] 上）的连续函数。建立公式

$$
\begin{array}{l} \int_ {0} ^ {1} f (t) d t = \frac {1}{n} \left(\frac {1}{2} f (0) + f \left(\frac {1}{n}\right) + f \left(\frac {2}{n}\right) + \dots + f \left(\frac {n - 1}{n}\right) + \frac {1}{2} f (1)\right) \\ - \sum_ {k = 1} ^ {2 p} \frac {b _ {2 k}}{(2 k) !} \frac {1}{n ^ {2 k}} (f ^ {(2 k - 1)} (1) - f ^ {(2 k - 1)} (0)) + R _ {p} (n) \end{array}
$$

其中

$$
\left| \mathrm{R} _ {p} (n \right| \leqslant \frac {4 e ^ {2 \pi}}{(2 \pi) ^ {2 p + 1}} \frac {1}{n ^ {2 p + 1}} \int_ {0} ^ {1} \left| f ^ {(2 p + 1)} (t) \right| d t.
$$

## 解答

求和上限应为 $p$。取 $g(s)=f(s/n)$，在 $[0,n]$ 采用单位步长的欧拉–麦克劳林公式，令 $A=\frac12g(0)+g(1)+\cdots+g(n-1)+\frac12g(n)$，则
$$
A=\int_0^n g(s)\,ds+
\sum_{k=1}^p\frac{b_{2k}}{(2k)!}\bigl(g^{(2k-1)}(n)-g^{(2k-1)}(0)\bigr)+E,
\qquad |E|\le C_p\int_0^n|g^{(2p+1)}(s)|\,ds,
$$
其中 $C_p=4e^{2\pi}/(2\pi)^{2p+1}$。将公式除以 $n$，用 $g^{(j)}(s)=n^{-j}f^{(j)}(s/n)$，并取 $R_p(n)=-E/n$，就得到以上限 $p$ 为准的所求式，其误差为
$$
|R_p(n)|\le C_p n^{-(2p+1)}\int_0^1|f^{(2p+1)}(t)|\,dt.
$$

若保留上限 $2p$，有些高阶导数可能不存在，且即使要求光滑性也不能保留题给界。例如固定 $p\ge1$、$n=1$，取 $F=f^{(2p+1)}$ 为光滑函数，在 $0$ 的邻域内恒为 $1$，在极小的正数 $\varepsilon$ 以后恒为 $0$，且 $0\le F\le1$。这样的 $f$ 可由积分得到。所有超过 $2p+1$ 阶的端点导数都为零，而 $\Delta F=-1$。与上限 $p$ 的正确公式相比，多出的项是固定非零的 $-b_{2p+2}\Delta F/(2p+2)!$，所以原余项必须增加一个固定非零量。然而正确余项的模和题给上界都不超过 $C_p\varepsilon$，令 $\varepsilon$ 充分小即矛盾。

---
