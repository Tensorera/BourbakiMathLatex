## 题面

设 $X, Y$ 为两个紧空间，$U$ 为 Banach 空间 $\mathcal{C}(X; \mathbf{R})$ 到 Banach 空间 $\mathcal{C}(Y; \mathbf{R})$ 中的连续线性映射，$\pi : X \to Y$ 为连续映射。假设对每个 $y \in Y$ 及每个函数 $f \in \mathcal{C}(X; \mathbf{R})$，

$$
\inf _ {\pi (x) = y} f (x) \leqslant (U \cdot f) (y) \leqslant \sup _ {\pi (x) = y} f (x).
$$

证明：在这些条件下，存在一个淡连续映射 $\sigma: y \mapsto \sigma_y$（从 Y 到 $\mathcal{M}_+(X)$ 中），使对每个 $y \in Y$，$\sigma_y$ 由 $\overline{\pi}^{-1}(y)$ 承载，且 $(U \cdot f)(\pi(x)) = \langle f, \sigma_{\pi(x)} \rangle$（对一切 $x \in X$）成立；反之亦然。（考察转置 $^t U$ 。）

## 解答

---
