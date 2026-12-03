## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

设 G = R。对每个实数 $\alpha > 1$，我们用下式定义 $f_{\alpha} \in L^{1}(\mathbf{R})$

$$
f _ {\alpha} (x) = \left\{ \begin{array}{l l} 2 & \text { if } 0 <   x <   1 \\ 1 & \text { if } 1 \leqslant x <   \alpha \\ 0 & \text { otherwise. } \end{array} \right.
$$

**a)** 函数 $f * \varepsilon_{x}$（$x \in R$）在 $\mathrm{L}^{1}(\mathbf{R})$ 中构成完全集，当且仅当 $\alpha$ 是无理数。

**b)** 函数 $f * \varepsilon_x$（$x \in \mathbf{R}$）在 $L^2(\mathbf{R})$ 中构成完全集。

## 解答

以角频率 $\xi$ 写 Fourier 变换。在 $\xi\ne0$ 时，
$$
\widehat f_\alpha(\xi)=\frac{2-e^{-i\xi}-e^{-i\alpha\xi}}{i\xi},
\qquad \widehat f_\alpha(0)=\alpha+1.
$$
因为两个单位模数之和为 $2$ 当且仅当两者同为 $1$，故非零频率的零点恰为同时满足 $\xi\in2\pi\mathbf Z$、$\alpha\xi\in2\pi\mathbf Z$ 的点。

**a)** 两条件有非零共同解当且仅当 $\alpha$ 有理。由 Wiener 的平移全性定理，$f_\alpha$ 的所有平移在 $L^1$ 中生成稠密子空间当且仅当其 Fourier 变换处处不为零。若有零点，在此点作 Fourier 求值即给出一个非零连续泛函，消灭所有平移。

**b)** 零点集至多可数，故为零测集。若 $u\in L^2$ 与所有平移正交，则 Plancherel 定理给出 $\widehat u\overline{\widehat f_\alpha}$ 的 Fourier 变换恒为零。这个乘积属于 $L^1$，由 Fourier 唯一性，它几乎处处为零。$\widehat f_\alpha$ 几乎处处不为零，故 $u=0$，所求平移全性成立。

---
