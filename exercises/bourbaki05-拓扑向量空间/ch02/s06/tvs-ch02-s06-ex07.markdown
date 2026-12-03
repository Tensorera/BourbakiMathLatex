## 题面

**a)** 设 F、G 是处于分离对偶中的两个向量空间，C 是 F 中一个弱闭凸锥。设 M 是 G 的一个有限维向量子空间。证明：或者存在 $y_0 \in \mathbf{C}$ ，使 $y_0 \in \mathbf{M}^\circ$ 且 $y_0 \neq 0$ ，或者存在 $z_0 \in \mathbf{M}$ ，使 $z_0 \in \mathbf{C}^\circ$ 且 $z_0 \neq 0$ （对 M 的维数作归纳论证）。如果 C 不含任何直线，而上述两个性质同时成立，证明 $z_0$ 不可能是 $\mathbf{C}^\circ$ 的代数内点。b) 设 $(a_{ij}), (b_{ij})$ 是两个具有 $n$ 行 $m$ 列实元素的矩阵，且 $a_{ij} > 0$ 对每一对 $(i,j)$ 成立。证明：存在唯一的值 $\lambda \in \mathbf{R}$ ，使得存在两个向量 $x = (x_j) \in \mathbf{R}^m$ 、$y = (y_i) \in \mathbf{R}^n$ ，满足关系 $x \neq 0, y \neq 0, x_j \geqslant 0, y_i \geqslant 0$ （对一切 $i,j$ ），并且最后满足

$$
\lambda \sum_ {j = 1} ^ {m} a _ {i j} x _ {j} \geqslant \sum_ {j = 1} ^ {m} b _ {i j} x _ {j} \quad \text { for } \quad 1 \leqslant i \leqslant n\tag{1}
$$

$$
\lambda \sum_ {i = 1} ^ {n} a _ {i j} y _ {i} \leqslant \sum_ {i = 1} ^ {n} b _ {i j} y _ {i} \quad \text { for } \quad 1 \leqslant j \leqslant m\tag{2}.
$$

（令 $c_{ij} = \lambda a_{ij} - b_{ij}$ （对 $1 \leqslant i \leqslant n$ ，$1 \leqslant j \leqslant m$ ），并令 $c_{n + i,j} = \delta_{ij}$ （Kronecker 指标，对 $1 \leqslant i \leqslant m$ ），证明问题归结为求一个非零向量 $x \in \mathbf{R}^m$ 与一个非零向量 $z = (z_i) \in \mathbf{R}^{n + m}$ ，使它们满足关系

$$
\sum_ {j = 1} ^ {m} c _ {i j} x _ {j} \geqslant 0 \quad \text { for } \quad 1 \leqslant i \leqslant n + m\tag{3}
$$

$$
\sum_ {i = 1} ^ {n + m} c _ {i j} z _ {i} = 0 \quad \text { for } \quad 1 \leqslant j \leqslant m\tag{4}
$$

以及 $z_{i} \geqslant 0$ （对 $1 \leqslant i \leqslant n + m$ ）。注意：如果 (3) 在某个值 $\lambda_0$ （$\lambda$ 的一个值）处有解，那么它对 $\lambda \geqslant \lambda_0$ 也有解；如果 (4) 对 $\lambda_0$ 有解，那么它对 $\lambda \leqslant \lambda_0$ 也有解。最后利用 $a)$ 。

## 解答

---
