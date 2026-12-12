## 题面

**第 3 题**

设 R 为正则局部环，I 为 R 的理想，A 为环 R/I。设 $\mathbf{x} = (x_{1}, \ldots, x_{d})$ 为 R 的一个坐标系，$\mathbf{y} = (y_{1}, \ldots, y_{m})$ 为 I 的一个极小生成系，于是 $m = [I/\mathfrak{m}_{R}\mathbf{l} : \kappa_{R}]$。

**a)** 当 I 包含于 $\mathfrak{m}_{\mathrm{R}}^{2}$ 时，定义 $\mathrm{H}_1(\mathbf{x},\mathrm{A})$ 到 $\mathrm{I} / \mathfrak{m}_{\mathrm{R}}\mathrm{I}$ 上的一个典范同构（考虑 Koszul 复形的正合列）。

**b)** 为使 $x_{i}$ 在 A 中的像构成 $m_{A}$ 的极小生成系，必须且只需 I 包含于 $m_{R}^{2}$。

**c)** 证明 $\kappa_{\mathrm{A}}$-向量空间 $H_1(\mathbf{x}, A)$ 的维数等于 $m - d + [\mathfrak{m}_{\mathrm{A}} / \mathfrak{m}_{\mathrm{A}}^{2} : \kappa_{\mathrm{A}}]$。

## 解答

对 $0\to I\to R\to A\to0$ 取 $\mathbf x$ 的 Koszul 同调。$K(\mathbf x,R)$ 是剩余域的分解，故有
$$
0\to H_1(\mathbf x,A)\to I/\mathfrak m_R I
\to R/\mathfrak m_R\to A/\mathfrak m_A\to0.
$$
这里后两项其实同构（$I$ 为真理想），所以 $H_1(\mathbf x,A)\simeq I/\mathfrak m_R I$，不需要 $I\subset\mathfrak m_R^2$。同构把一个循环提升到 $K_1(\mathbf x,R)$ 后取微分，得到在 $I/\mathfrak m_R I$ 的类，故为典范。这给 a)。

**b)** $x_i$ 像是否最小生成，等价于 $\mathfrak m_R/\mathfrak m_R^2\to\mathfrak m_A/\mathfrak m_A^2$ 是否单射，而其核为 $(I+\mathfrak m_R^2)/\mathfrak m_R^2$。

**c)** 若左边仍指完整的 $\mathbf x$，原式在一般 $I$ 上不成立，例如 $R=k[[x]],I=(x)$，左边一维而右边为零。正确的右边计算的是关于 $\mathfrak m_A$ 极小生成系的第一 Koszul 同调。确实，用可逆矩阵对 $\mathbf x$ 在 $A$ 中的像作初等换元，它可写成一个极小生成组 $\mathbf z$ 加 $d-e$ 个零元，其中 $e=\dim_k\mathfrak m_A/\mathfrak m_A^2$。Koszul 复形随之分成 $K(\mathbf z,A)$ 张一个零微分外代数，故 $H_1(\mathbf x,A)\simeq H_1(\mathbf z,A)\oplus k^{d-e}$。结合 a) 的维数 $m$ 得 $\dim H_1(\mathbf z,A)=m-d+e$。

---
