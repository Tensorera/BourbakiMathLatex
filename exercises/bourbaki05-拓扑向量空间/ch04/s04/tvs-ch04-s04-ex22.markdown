## 题面

设 $\mathbf{X}$ 是一个实 Banach 空间，$\mathbf{E}$ 是 $\mathbf{X}$ 的一个有限维子空间。

**a)** 设 S 是 X 中的单位球面。证明：对每个 $\varepsilon > 0$ ，存在有限多个线性无关的点 $z_{i} \in S$ （ $1 \leqslant i \leqslant r$ ），使得对每个 $x \in S \cap E$ ，存在一个指标 $i$ 使得 $\| x - z_{i} \| \leqslant \varepsilon$ 。

**b)** 设 $z_{i}^{\prime}(1 \leqslant i \leqslant r)$ 是对偶 $E^{\prime}$ （$E$ 的对偶）中的点，满足 $\| z_{i}^{\prime}\| \geqslant 1$ 对每个 $i$ ，且 $\langle z_i, z_j' \rangle = \delta_{ij}$ （Kronecker 符号），并设 $F$ 是余维数为 $r$ 的闭子空间（$E$ 中的），它与 $\mathbf{E}'$ 中由诸 $z_{i}^{\prime}$ 生成的子空间正交。证明：对每个 $x\in \mathrm{S}\cap \mathrm{E}$ 以及每个 $y\in \mathrm{F}$ ，$\| x + y\| \geqslant 1 - \varepsilon$ ，特别地 $\mathrm{E}\cap \mathrm{F} = \{0\}$ ，从而和 $\mathrm{E} + \mathrm{F}$ 是拓扑直和。

**c)** 由 $b)$ 推出：连续投影 $P$ （从 $\mathrm{E} + \mathrm{F}$ 到 $\mathrm{E}$ 上的、对应于拓扑直和分解 $\mathrm{E} \oplus \mathrm{F}$ 的）的范数 $\| P \| < 1 / (1 - \varepsilon)$ 。

## 解答

**(a)** 一般有限维 $X$ 不满足要求。例如 $X=E=\mathbb R$ 时，$\varepsilon<2$ 使 $\{-1,1\}$ 必须同时选取，二者线性相关。下一题所用的 $X$ 是无限维，此时命题成立：先取 $S\cap E$ 的有限 $\varepsilon/2$ 网 $x_i$，再逐次在 $x_i$ 任意小的邻域内选 $X$ 的单位向量 $z_i$，使其不属于前面向量的张成。因为真有限维子空间没有内点，先在其外取接近 $x_i$ 的非零向量再归一化即可。取 $\|z_i-x_i\|<\varepsilon/2$，得到所需网。$E=0$ 则取空网。

**(b)** 这里的泛函与公共核都应在 $X$ 的空间中，并需要在每个网点处取范数一的支撑泛函 $f_i\in X'$，满足 $f_i(z_i)=1$。无须令它们双正交。取 $F=\bigcap_i\ker f_i$（余维至多网点数）。对 $x\in S\cap E$，选 $\|x-z_i\|\le\varepsilon$。若 $y\in F$，则
$$
\|x+y\|\ge f_i(x+y)=f_i(x)\ge f_i(z_i)-\|x-z_i\|\ge1-\varepsilon .
$$
定理所用场合取 $0<\varepsilon<1$，这给 $E\cap F=0$，且按比例推广到任意 $x\in E,y\in F$ 给 $\|x+y\|\ge (1-\varepsilon)\|x\|$。所以到 $E$ 的投影连续，和为拓扑直和。若需要余维恰为 $r$，可在无限维 $X$ 中再加泛函，使核的余维扩大到 $r$，同一估计仍成立。

只知道题面的 $\|z_i'\|\ge1$ 和双正交不能替代上述范数一条件。即使放到 $X'$ 中仍有反例：取 $X=\mathbb R^3$ 赋 Euclid 范数、$E=\mathbb Re_1$、$\varepsilon=1/4$；令 $z_\pm=\pm\cos(1/10)e_1+\sin(1/10)e_2$，它们覆盖 $S\cap E$。将 $f_\pm$ 定为这两个向量与 $y=-e_1+e_3/10$ 组成的基上的相应坐标泛函，便满足双正交且范数至少一。公共核为 $\mathbb R y$，但 $\|e_1+y\|=1/10<1-\varepsilon$。

**(c)** (b) 的估计给 $\|P\|\le1/(1-\varepsilon)$。要得严格的界，可一开始以任意 $0<\varepsilon_0<\varepsilon$ 构造网和公共核，再用 $\|P\|\le1/(1-\varepsilon_0)<1/(1-\varepsilon)$。仅由一个已给的非严格估计不能推出严格不等式。

---
