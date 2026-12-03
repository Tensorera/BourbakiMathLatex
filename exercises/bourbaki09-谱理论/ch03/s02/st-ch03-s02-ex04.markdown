## 题面

设 $\alpha \in ]0,1]$ 。设 I 是 $\mathbf{R}$ 的一个紧区间。我们用 $\mathcal{C}^{\alpha}(\mathrm{I})$ 表示 $\mathcal{C}(\mathrm{I})$ 的由满足下列条件的函数 $f$ 组成的向量子空间：存在 $\mathrm{C} \geqslant 0$ 满足

$$
| f (x) - f (y) | \leqslant \mathrm{C} | x - y | ^ {\alpha}
$$

对所有 $(x,y)\in\mathrm{I}\times\mathrm{I}$ 成立。

我们赋给 $\mathcal{C}^{\alpha}(\mathrm{I})$ 范数

$$
\| f\|_{\alpha} = \sup_{x\in \mathrm{I}}|f(x)| + \sup_{\substack{(x,y)\in \mathrm{I}\times \mathrm{I}\\ x\neq y}}\frac{|f(x) - f(y)|}{|x - y|^{\alpha}}.
$$

**a)** 空间 $\mathcal{C}^{\alpha}(\mathrm{I})$ 是巴拿赫空间。

**b)** 典范单射 $\mathcal{C}^{\alpha}(\mathrm{I})\to \mathcal{C}(\mathrm{I})$ 是紧的。

**c)** 若 $0 < \alpha < \beta \leqslant 1$，则典范单射 $\mathcal{C}^{\beta}(\mathrm{I}) \to \mathcal{C}^{\alpha}(\mathrm{I})$ 是紧的。

**d)** 索伯列夫空间 $\mathrm{H}^{1}(\mathring{\mathrm{I}})$（参见 IV, p. 221, 第 14 目）等同于 $\mathcal{C}^{1/2}(\mathrm{I})$ 的一个子空间，但典范单射 $\mathrm{H}^{1}(\mathring{\mathrm{I}}) \to \mathcal{C}^{1/2}(\mathrm{I})$ 不是紧的。

## 解答

记 Hölder 半范数为 $[f]_\alpha$。

**a)** 若 $(f_j)$ 在给定范数下 Cauchy，则一致收敛于连续 $f$。对固定 $j$，将 $[f_j-f_k]_\alpha$ 的 Cauchy 界在每对不同点上令 $k\to\infty$，得到同样的 $[f_j-f]_\alpha$ 界。于是 $f$ 为 $\alpha$-Hölder，且 $f_j\to f$ 在给定范数下成立，故完备。

**b)** 单位球有一致上界及共同的 $\alpha$-Hölder 估计，因而等度连续。Arzelà–Ascoli 定理给出它在 $C(I)$ 中相对紧。

**c)** 对 $C^\beta$ 中有界的序列，由 b) 取一致收敛子列。对其中任意两项之差 $h$，有统一界 $[h]_\beta\le M$。给定 $\delta>0$，当 $|x-y|\le\delta$ 时，$\alpha$ 差商至多 $M\delta^{\beta-\alpha}$；当 $|x-y|>\delta$ 时，至多 $2\|h\|_\infty/\delta^\alpha$。先取小 $\delta$，再对该子列取大下标，即得它在 $C^\alpha$ 中 Cauchy。由 a) 完备性，它有 $C^\alpha$ 极限，故单射紧。

**d)** 设 $I=[a,b]$ 非退化。每个 $H^1$ 元素有绝对连续代表，且由基本定理和 Cauchy–Schwarz，
$$
|f(t)-f(s)|\le\|f'\|_2|t-s|^{1/2}.
$$
一致范数也受 $H^1$ 范数控制，例如从 $t_0$ 处不超过 $\|f\|_2/\sqrt{b-a}$ 的点值出发，再用上述估计。因此得到连续单射。取内部点 $x_0$ 与非恒定 $\eta\in C_c^\infty((-1,1))$，令 $f_\varepsilon(x)=\sqrt{\varepsilon}\,\eta((x-x_0)/\varepsilon)$。当支撑在 $I$ 内，$\|f_\varepsilon\|_2=\varepsilon\|\eta\|_2$、$\|f_\varepsilon'\|_2=\|\eta'\|_2$，故它们在 $H^1$ 中有界，且一致趋零。但在固定 $s\ne t$ 且 $\eta(s)\ne\eta(t)$ 对应的两点上，$1/2$-Hölder 差商恒为 $|\eta(s)-\eta(t)|/\sqrt{|s-t|}>0$。故不能在 $C^{1/2}$ 中有收敛子列，证明不紧。若允许 $I$ 为单点，前三项仍成立，d) 的非紧结论则须排除这一退化情形。

---
