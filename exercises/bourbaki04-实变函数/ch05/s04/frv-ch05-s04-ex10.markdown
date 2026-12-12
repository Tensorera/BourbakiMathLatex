## 题面

对每个数 $\alpha > 0$ 推出公式

$$
1 ^ {\alpha n} + 2 ^ {\alpha n} + \dots + n ^ {\alpha n} \sim \frac {n ^ {\alpha n}}{1 - e ^ {- \alpha}}
$$

其中 n 趋于 $+\infty$ 。

## 解答

以 $n^{\alpha n}$ 除原和，并令 $j=n-k$。对固定 $j\ge0$，$(1-j/n)^{\alpha n}\to e^{-\alpha j}$；对 $j<n$ 总有 $(1-j/n)^{\alpha n}\le e^{-\alpha j}$。把其余项补为零，由几何级数控制并逐项取极限得归一化极限 $\sum_{j\ge0}e^{-\alpha j}=1/(1-e^{-\alpha})$。

---
