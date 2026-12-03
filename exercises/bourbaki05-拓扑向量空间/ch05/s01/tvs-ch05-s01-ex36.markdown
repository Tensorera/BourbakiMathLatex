## 题面

\* 记号与习题 35 中的相同。

**a)** 设 $a$ 是 $\mathbf{E}$ 中范数为 1 的向量，$\mathrm{K}_{\varepsilon}$ 是所有 $x \in \mathbf{S}$（满足 $|\langle x|a\rangle| \leqslant \sin \varepsilon$）组成的集，$\mathrm{L}_{\varepsilon}$ 是所有 $x \in \mathbf{S}$（满足 $d(x, \mathrm{S}_a) \geqslant \varepsilon$）组成的集（其中 $\mathrm{S}_a$ 是 $\mathbf{S}$ 中所有正交于 $a$ 的点组成的集）。证明：对足够小的 $\varepsilon > 0$，我们有 $m(\mathrm{K}_{\varepsilon}) \geqslant 4e^{-n\varepsilon^2 / 2}$ 与 $m(\mathrm{L}_{\varepsilon}) \leqslant 4e^{-n\varepsilon^2 / 2}$（注意测度 $m$ 在映射 $x \mapsto \langle x|a\rangle$（从 $\mathbf{S}$ 到区间 $[-1, 1]$（$\mathbf{R}$ 的）中）下的像形如 $c_n(1 - t^2)^{(n-3)/2}dt$，其中 $c_n > 0$ 为适当的常数）。

**b)** 设 f 是从 S 到 R 中的连续映射，$\mathbf{M}(f)$ 是一个实数，使得所有 $x \in S$（对之 $f(x) \leqslant \mathbf{M}(f)$（相应地 $f(x) \geqslant \mathbf{M}(f)$）者）组成的集对 m 有测度 $\geqslant \frac{1}{2}$。设 B 是所有 $x \in S$（满足 $f(x) = \mathbf{M}(f)$）组成的集。由 a) 推出：对每个足够小的 $\varepsilon > 0$，所有 $x \in S$（满足 $d(x, B) \geqslant \varepsilon$）组成的集对 m 的测度至多等于 $4e^{-n\varepsilon^{2}/2}$。

**c)** 对每个 $\varepsilon > 0$，令 $h(n, \varepsilon)$ 为最小的整数 $h \geqslant 1$，对它存在 S 中的点 $x_1, \ldots, x_h$ 使得 $S = \bigcup_{i=1}^{h} B(x_i, \varepsilon)$；证明 $\lim_{\varepsilon \to 0} (\log h(n, \varepsilon)) / |\log \varepsilon| = n$。

**d)** 回顾 E 是维数 n 的实希尔伯特空间。设 k 是一个正整数，$\varepsilon$、$\varepsilon'$ 是两个严格正的数，满足 $4h(k, \varepsilon) < e^{n\varepsilon'^{2}/2}$。设 f 是从 S 到 R 中的映射，使得对 S 中所有 x, y 有 $|f(x) - f(y)| \leqslant \|x - y\|$，并设 $\mathbf{M}(f)$ 是满足 b) 中所述关系的实数。证明：存在 E 的一个维数为 k 的向量子空间 F，满足下列条件：对每个 $x \in F \cap S$，存在 $F \cap S$ 中的一点 y，使得 $\|x - y\| < \varepsilon$ 且 $|f(y) - \mathbf{M}(f)| \leqslant \varepsilon'$。

## 解答

---
