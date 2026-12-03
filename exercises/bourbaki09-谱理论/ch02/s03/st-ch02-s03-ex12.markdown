## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

设 J 为满足如下条件的 $f \in \mathcal{S}(\mathbf{R}^3)$ 组成的集合：$\mathcal{F}(f)$ 在球面 $\mathbf{S}_2$ 上为零。设 I 为满足如下条件的 $f \in \mathrm{J}$ 组成的集合：$(\partial/\partial y_1)(\mathcal{F}(f))$ 在 $\mathbf{S}_2$ 上为零。设 $\overline{\mathrm{I}}$ 与 $\overline{\mathrm{J}}$ 为 I 与 J 在 $\mathrm{L}^1(\mathbf{R}^3)$ 中的闭包。则我们有 $\mathrm{V}(\overline{\mathrm{I}}) = \mathrm{V}(\overline{\mathrm{J}}) = \mathbf{S}_2$，但 $\overline{\mathrm{I}} \neq \overline{\mathrm{J}}$。（设 $\mu$ 为 $\mathbf{S}_2$ 上质量为 1、在 $\mathbf{R}^3$ 的正交群下不变的正测度；利用 II，第 269 页，练习 20 的 c)，证明 $f(t) = t_1\mathcal{F}(\mu)(t)$ 是 $\mathrm{L}^\infty(\mathbf{R}^3)$ 中与 I 正交但不与 J 正交的元素。）

## 解答

取 Fourier 变换 $\widehat f(y)=\int f(t)e^{-2\pi i\,t\cdot y}dt$。$\overline I,\overline J$ 都是闭卷积理想。先在 Schwartz 类中用乘积及导数法则验证，再用 Schwartz 类在 $L^1$ 中的稠密性和卷积的连续性传到闭包。它们的 Fourier 变换均在 $\mathbf S_2$ 为零。对球外任一点，取支集与球不交且在该点非零的 $C_c^\infty$ 函数作 Fourier 变换，所得 Schwartz 函数属于 $I$。故两个理想的零点集都恰为 $\mathbf S_2$。

令 $\mu$ 为单位球面上的归一化面积测度。绕 $t$ 的方向用纬度积分，
$$
\widehat\mu(t)=\frac{\sin(2\pi|t|)}{2\pi|t|},
$$
在 $t=0$ 处取连续值。因而 $b(t)=t_1\widehat\mu(t)$ 有界，且对 Schwartz 函数 $f$，Fubini 给出
$$
\int_{\mathbf R^3} f(t)b(t)\,dt
=-\frac1{2\pi i}\int_{\mathbf S_2} \partial_1\widehat f(y)\,d\mu(y).
$$
所以 $b$ 消灭 $I$ 及其 $L^1$ 闭包。取 $\widehat f(y)=y_1(|y|^2-1)\eta(y)$，其中 $\eta\in C_c^\infty$ 且在球面邻域等于 $1$。这给出 $f\in J$，但 $\partial_1\widehat f=2y_1^2$ 在球面上的积分严格正。因此 $b$ 不消灭 $J$，两闭包不同。

---
