## 题面

建立公式

$$
\begin{array}{l} \frac {1}{2} f (x) - f (x + 1) + f (x + 2) - \dots - f (x + 2 n - 1) + \frac {1}{2} f (x + 2 n) \\ = \sum_ {k = 1} ^ {p} \frac {b _ {2 k}}{(2 k) !} (2 ^ {2 k} - 1) (f ^ {(2 k - 1)} (x + 2 n) - f ^ {(2 k - 1)} (x)) + V _ {p} (x, n) \end{array}
$$

其中

$$
\left| \mathrm{V} _ {p} (x, n) \right| \leqslant \frac {4 e ^ {2 \pi} \left(2 ^ {2 p + 1} + 1\right)}{(2 \pi) ^ {2 p + 1}} \int_ {x} ^ {x + 2 n} \left| f ^ {(2 p + 1)} (t) \right| d t
$$

（把欧拉–麦克劳林公式应用于 $g(x) = f(2x)$ ）。

## 解答

设 $A_h$ 为区间 $[x,x+2n]$ 上步长 $h$ 的梯形节点和（每个端点权重为 $1/2$，内部节点权重为 $1$），取 $h=1,2$。题面左端恰为 $2A_2-A_1$，因为偶数节点在两和中都出现，奇数节点只在 $A_1$ 中出现。

对 $g_h(s)=f(x+hs)$ 在 $0\le s\le 2n/h$ 使用单位步长欧拉–麦克劳林公式。置 $\Delta_j=f^{(j)}(x+2n)-f^{(j)}(x)$，则
$$
A_h=\frac1h\int_x^{x+2n}f(t)\,dt
+\sum_{k=1}^p\frac{b_{2k}}{(2k)!}h^{2k-1}\Delta_{2k-1}+E_h .
$$
由本节余项估计及变量代换，
$$
|E_h|\le C_p h^{2p}\int_x^{x+2n}|f^{(2p+1)}(t)|\,dt,\qquad
C_p=\frac{4e^{2\pi}}{(2\pi)^{2p+1}}.
$$
作 $2A_2-A_1$，积分项相消，导数系数增加因子 $2^{2k}-1$，余项 $V_p=2E_2-E_1$ 的估计为 $C_p(2^{2p+1}+1)\int_x^{x+2n}|f^{(2p+1)}(t)|\,dt$。这就是所求式。

---
