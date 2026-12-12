## 题面

设 C 是向量空间 E 中以 0 为顶点的凸锥；若 $(x_{i})_{1\leqslant i\leqslant n}$ 是 C 中点的有限族，使得 $\sum_{i = 1}^{n}\lambda_{i}x_{i} = 0$ 对某一族数 $\lambda_{i} > 0$ 成立，则 C 包含由诸 $x_{i}$ 生成的 E 的向量子空间。

## 解答

凸锥对非负线性组合封闭。对每个 $i$，由题设有
$$
-x_i=\sum_{j\ne i}(\lambda_j/\lambda_i)x_j\in C.
$$
任何由 $x_i$ 生成的向量都是各 $x_i$ 与 $-x_i$ 的非负线性组合，故属于 $C$。

---
