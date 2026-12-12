## 题面

对每个数 $\alpha > 0$ 推出公式

$$
(1!) ^ {- \alpha / n} + (2!) ^ {- \alpha / n} + \dots + (n!) ^ {- \alpha / n} \sim \frac {1}{\alpha} \frac {n}{\log n}
$$

其中 $n$ 趋于 $+\infty$ （把每一项 $(p!)^{-\alpha / n}$ 与 $n^{-\alpha p / n}$ 比较）。

## 解答

令 $a_n=n/\log n$。若 $p/a_n\to t\in(0,\infty)$，Stirling 公式给 $\log(p!)/n\to t$，在 $\delta\le p/a_n\le T$ 上一致成立。于是归一化后的这一段和趋于 $\int_\delta^T e^{-\alpha t}dt$。$p/a_n<\delta$ 的归一化贡献不超过 $\delta$，因为各项至多为 $1$。对 $p\ge\sqrt n$，用阶乘后半部得 $\log(p!)\ge (p/2-1)\log(p/2)\ge p\log n/5$（充分大 $n$）。故 $p/a_n>T$ 的部分由归一化几何尾和控制，其上极限不超过 $\int_T^\infty e^{-\alpha t/5}dt$。令 $\delta\downarrow0$、$T\to\infty$，得归一化极限 $\int_0^\infty e^{-\alpha t}dt=1/\alpha$。

---
