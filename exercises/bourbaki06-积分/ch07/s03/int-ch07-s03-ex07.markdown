## 题面

设 G 为幺模群 $\mathbf{SL}(n,\mathbf{R})$，$\Gamma$ 为由行列式为 1 且元素为整数的矩阵构成的 G 的子群。证明通过对 n 作归纳，齐性空间上每个不变测度 $\mu$ 在 $G/\Gamma$ 上都是有界的，并且对 $f \in \mathcal{K}(\mathbf{R}^{n})$，适当选取 $\mu$ 后有

$$
\int_ {\mathbf {R} ^ {n}} f (x) d x = \int_ {\mathrm{G} / \Gamma} \left(\sum_ {z \in \mathbf {Z} ^ {n}, z \neq 0} f (X \cdot z)\right) d \mu (\dot {X})\tag{1}
$$

$(\dot{X} = X\Gamma)$。令 $G'$ 为 $G$ 的子群，保持基向量 $(1,0,0,\ldots,0)$ 不变，从而可将 $G/G'$ 与 $\mathbf{R}^n$ 识别。令 $G'' = G' \cap \Gamma$。令 $H$ 为由形如 $\begin{pmatrix} 1 & w \\ 0 & Y \end{pmatrix}$ 的 $G'$ 中的矩阵组成的子群，其中 $Y \in \mathbf{SL}(n-1, \mathbf{R})$ 的元素为整数。则 $H/G''$ 是紧的，并且根据归纳假设，$G'/H$ 具有有限不变测度，因此根据命题 12, §2, No. 8，$G'/G''$ 具有有限不变测度。应用 §2 的 Exer. 6 以及 A, VII, §4 的 Exer. 20 b)，证明对 $f \in \mathcal{K}(\mathbf{R}^n)$，

$$
a \int_ {\mathbf {R} ^ {n}} f (x) d x = \int_ {\mathrm{G} / \Gamma} \left(\sum f (X \cdot m)\right) d \mu (\dot {X}),
$$

其中求和遍及向量 $m = (m_1, \ldots, m_n)$ 的集合，这些向量的坐标是互素的整数（A, VII, §1, No. 2, Th. 1）。将此应用于函数 $f(2x), f(3x), \ldots$ 并求和，证明 (1)。然后将 $f$ 替换为函数 $x \mapsto \varepsilon^n f(\varepsilon x)$，其中 $f \geqslant 0$，并令 $\varepsilon$ 趋于 0，证明 $G/\Gamma$ 的每个紧子集的测度都 $\leqslant 1$。

## 解答

---
