## 题面

\* 设 $\mathrm{E}$ 是维数 $n$ 的实希尔伯特空间，并设 $\gamma$ 是 $\mathrm{E}$ 上的一个正测度，使得 $\int_{\mathrm{E}} e^{i\langle x|y\rangle} d\gamma(y) = \exp(-\pi \|x\|^2/2)$ 对所有 $x \in \mathrm{E}$ 成立（INT, IX, § 6, No. 5）。设 $m$ 是 E 的单位球面 S 上范数为 1 且在 E 的自同构群下不变的唯一正测度。

**a)** 设 $p$ 是 $\mathbf{E}$ 上的连续函数，满足 $p(t,x) = t.p(x)$（对所有 $x\in S$ 及所有正实数 $t$）。证明 $\int_{\mathbf{E}}pd\gamma = c_n\int_{\mathbf{S}}pdm$，其中 $c_{n} = \pi^{1 / 2}\Gamma (n / 2) / \Gamma ((n + 1) / 2)$。

**b)** 证明：存在一个常数 $\mathbf{C} > 0$（与 $n$ 无关），使得

$$
\int_ {E} \sup _ {1 \leqslant i \leqslant n} | \langle x | e _ {i} \rangle | d \gamma (x) \geqslant C. (\log n) ^ {1 / 2}
$$

对 E 的每个标准正交基 $(e_1, \dots, e_n)$。

**c)** 设 $\varepsilon > 0$，并设 $k$ 是一个正整数。由 $b$ ) 与习题 12（V, p. 63）及习题 36, $d$ ) 推出：若 $n$ 足够大，则对每个维数为 $n$ 的实赋范空间 V，存在 V 的一个维数为 $k$ 的向量子空间 W，满足下列性质：存在一个实希尔伯特空间 $\mathbf{W}_1$（维数为 $k$），以及一个双射线性映射 $u$（从 W 到 $\mathbf{W}_1$ 上），使得 $\sup (\| u \|, \| u^{-1} \|) \leqslant 1 + \varepsilon$。

## 解答

**a)** 按题中 $e^{i\langle x,y\rangle}$ 约定，$\gamma$ 是协方差 $\pi I$ 的中心高斯概率测度。极坐标给半径 $R$ 与方向独立，方向均匀；一次正齐次性给 $\int p\,d\gamma=\mathbf E R\int p\,dm$。径向积分比值为
$$
\mathbf E R=\sqrt{2\pi}\,\frac{\Gamma((n+1)/2)}{\Gamma(n/2)}.
$$
题给常数的 Gamma 比例和尺度与所给特征函数不相容，例如取 $p(x)=\|x\|$ 即可检验。

**b)** 正交坐标为独立 $N(0,\pi)$。取 $t=\sqrt{\log n}$，单个坐标绝对值超过 $t$ 的概率至少为 $c\exp(-(t+1)^2/(2\pi))$，只积分 $[t,t+1]$ 即得。$n$ 乘此下界趋于无穷，故最大值超过 $t$ 的概率从某个 $n$ 起至少 $1/2$。期望因而至少为 $t/2$；调小常数兼顾有限多个剩余 $n$。

**c)** 由习题 12 b) 在 $V$ 中取得维数 $m=\lfloor c_0 n\rfloor$ 的空间 $F$，在 Hilbert 单位球面上 $f(x)=\|x\|$ 是欧氏 $1$-Lipschitz，且 $f(x)\ge\frac12\max_j|x_j|$。a)、b) 和 $\mathbf E R\le\sqrt{\pi m}$ 给球面平均 $\int f\,dm\ge c\sqrt{\log m/m}$。习题 36 b) 与 Lipschitz 性给 $m\{|f-M|>t\}\le4e^{-mt^2/2}$，积分知中位数与平均之差 $O(1/\sqrt m)$。故 $m M^2\to\infty$。

固定小 $\eta,\delta>0$（最后只依赖题给 $\varepsilon$）。习题 36 d) 用覆盖半径 $\delta$、容差 $\eta M$，因为 $h(k,\delta)$ 固定而 $mM^2\to\infty$，得到某个 $k$ 维空间 $W$ 的球面上所有点在弦长 $\delta$ 内有一个满足 $(1-\eta)M\le f\le(1+\eta)M$ 的点。令 $L$ 为该球面上的最大范数，三角不等式给 $L\le(1+\eta)M+\delta L$，而最小值至少 $(1-\eta)M-\delta L$。先选 $\eta,\delta$ 小，使所得上界与下界的比不超过 $(1+\varepsilon)^2$。用这两个界的几何均值对 Hilbert 范数作整体缩放，即所得同构和逆的范数均至多 $1+\varepsilon$。

---
