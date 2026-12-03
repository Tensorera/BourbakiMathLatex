## 题面

赋范空间 E（实的或复的）称为一致凸的，如果对每个 $\varepsilon$（满足 $0 < \varepsilon < 2$），存在 $\delta > 0$，使得 E 中的关系 $\|x\| \leqslant 1$、$\|y\| \leqslant 1$、$\|x - y\| \geqslant \varepsilon$ 蕴含 $\left\|\frac{1}{2}(x + y)\right\| \leqslant 1 - \delta$。一致凸空间是严格凸的（V, p. 67, 习题 27）。我们称 E 是一致光滑的，如果对每个 $\varepsilon > 0$，存在 $\eta > 0$，使得关系 $\|x\| \geqslant 1$、$\|y\| \geqslant 1$、$\|x - y\| \leqslant \eta$ 蕴含不等式 $\|x + y\| \geqslant \|x\| + \|y\| - \varepsilon \|x - y\|$。这等价于：对每个 $\varepsilon > 0$，存在 $\rho > 0$，使得关系 $\|x\| = 1$、$\|y\| \leqslant \rho$ 蕴含不等式

$$
\| x + y \| + \| x - y \| \leqslant 2 + \varepsilon \| y \|.
$$

一致光滑空间是光滑的（V, p. 66, 习题 26）。

**a)** 证明：若 E 一致凸，则它的强对偶 $E'$ 一致光滑；若 E 一致光滑，则 $E'$ 一致凸；唯一的支撑映射（V, p. 67, 习题 29）在 E 的单位球面 S 上的限制是一个从 S 到单位球面 $S'$（$E'$ 的）中的映射，它关于 E 与 $E'$ 的范数拓扑是连续的。

**b)** 证明：若 E 一致凸，且 E 上的一个滤子 $\mathfrak{F}$ 收敛于 $x_{0}$（对拓扑 $\sigma(\mathrm{E}, \mathrm{E}')$）并满足 $\lim_{\mathfrak{F}} \|x\| = \|x_{0}\|$，则 $\mathfrak{F}$ 对 E 的初始拓扑收敛于 $x_{0}$。

**c)** 证明：一致凸或一致光滑的 Banach 空间是自反的（利用 b) 与 c)，并利用 IV, p. 60, 习题 12）。（cf. V, p. 72, 习题 14。）

**d)** 把 V, p. 10 的 th. 1 的第一部分以及 V, p. 11 的 cor. 1 与 2 推广到一致凸 Banach 空间。

## 解答

---
