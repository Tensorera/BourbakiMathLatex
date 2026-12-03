## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

我们称 $\widehat{\mathbf{G}}$ 中的 C 集是指 $\widehat{\mathbf{G}}$ 的具有下列性质的闭子集 E：若 $f\in \mathrm{L}^{1}(\mathrm{G})$，若 $\mathcal{F}(f)$ 在 E 上为零，且若 $\varepsilon >0$，则存在函数 $g\in \mathrm{L}^{1}(\mathrm{G})$，使得 $\| f - f*g\| \leqslant \varepsilon$ 且 $\operatorname {Supp}(\mathcal{F}(g))$ 是紧的并与 E 不相交。

**a)** 若 E 是 $\widehat{G}$ 中的 C 集，则恰存在 $\mathrm{L}^1 (\mathrm{G})$ 的唯一闭理想 I 使得 $\mathrm{V(I)} = \mathrm{E}$。

**b)** $\widehat{\mathrm{G}}$ 的每个单点子集都是 C 集。

**c)** 两个 C 集的并是 C 集。

**d)** 由 C 集经平移得到的每个集合都是 C 集。

**e)** 设 H 为 $\widehat{\mathbf{G}}$ 的闭子群，E 为 H 的闭子集，E' 为 E 相对于 H 的边界。若 E' 是相对于 $\widehat{\mathbf{G}}$ 的 C 集，则 E 是关于 $\widehat{\mathbf{G}}$ 的 C 集。（利用 II，第 270 页，练习 21。）

**f)** 在 $R^{n}$ 中，有限个闭半空间的交 E 是 C 集。（对 E 生成的仿射子空间的维数用归纳法，利用 b)、c)、d)、e)。

## 解答

记 $J_E=\{f\in L^1(G):\widehat f|_E=0\}$。反复使用 II.252 页的紧频谱逼近和正则性结论。前者给出带紧 Fourier 支集的卷积近似核。后者说明，闭理想的零点集为 $E$ 时，所有 Fourier 支集紧且与 $E$ 不交的元素都属于该理想，其中特别可找到任意紧集上的局部截断。也可用本节练习 2 构造局部截断。

**a)** 由正则性，$V(J_E)=E$。若 $I$ 是零点集为 $E$ 的闭理想，则 $I\subset J_E$。对 $f\in J_E$，用 C 集条件以 $f*g$ 逼近 $f$。每个 $f*g$ 的 Fourier 支集紧且与 $E$ 不交，故属于 $I$，由闭性得到 $f\in I$。

**b)** 对点 $\chi$，Ditkin 条件 II.255 页命题 3 给出 $f*g$ 任意逼近 $f$，并且 $\widehat g$ 在 $\chi$ 的邻域为零。再将 $g$ 与一个适当的紧频谱近似核卷积，保持此消失条件并使其 Fourier 支集紧，增加的误差可任意小。这也表明空集是 C 集，因为只用紧频谱近似核即可。

**c)** 设 $\widehat f$ 在 $E_1\cup E_2$ 上为零。先取 $g_1$，使 $f*g_1$ 逼近 $f$，且 $\widehat g_1$ 的紧支集避开 $E_1$。再对 $f*g_1$ 与 $E_2$ 应用定义，得到 $f*g_1*g_2$ 逼近 $f*g_1$，且 $\widehat g_2$ 的紧支集避开 $E_2$。所求近似核取 $g_1*g_2$。

**d)** 对函数乘以酉特征标是等距卷积代数自同构，在 Fourier 一侧对应于平移。因此近似性质随着集合平移而转移。

**e)** 设 $E'$ 为 $E$ 在 $H$ 中的边界，且 $\widehat f|_E=0$。先由 $E'$ 的 C 集性质，以 $v=f*g_0$ 任意逼近 $f$，其中 $S=\operatorname{supp}\widehat g_0$ 紧且与 $E'$ 不交。于是 $S\cap E$ 和 $S\cap(H\setminus E)$ 是两个不交的紧集。取 $a\in L^1(G)$，使 $\widehat a=1$ 在 $S\cap E$ 的某个邻域，且 $\operatorname{supp}\widehat a$ 紧并避开 $S\cap(H\setminus E)$。这是对两个不交紧集应用正则性所得。令 $v_1=v*a$，$v_2=v-v_1$。则 $\widehat v_1|_H=0$，且 $\operatorname{supp}((1-\widehat a)\widehat g_0)$ 紧并避开 $E$。

对 $v_1$ 应用 II.270 页练习 21，取有限测度 $\mu$ 使 $\widehat\mu=1$ 在 $H$ 的邻域，且 $\|v_1*\mu\|_1$ 任意小。于是
$$
g=g_0*(\delta_e-a)+g_0*a*(\delta_e-\mu)
$$
属于 $L^1(G)$，其中把 $a$ 视为绝对连续测度。第一项的 Fourier 支集是上面避开 $E$ 的紧集的子集，第二项紧支且在 $H$ 的邻域为零。又 $f*g=v-v_1*\mu$，总误差可任意小。

**f)** 对 $E$ 的仿射包维数归纳，空集及单点由 b) 处理。平移使仿射包为线性子空间 $H$。把原有限个不等式限制在 $H$ 上，舍去恒真条件。若一个点满足所有其余不等式的严格式，它是相对内点。若点在某个非恒定边界超平面，任何相对邻域都有违反该不等式的点，故它在相对边界。于是相对边界是若干 $E$ 与这些超平面交集的并。每个交集仍为有限闭半空间的交，且其仿射包维数降低。由归纳以及有限次用 c)，相对边界是 C 集。用 e) 得到 $E$，最后用 d) 恢复原平移。

---
