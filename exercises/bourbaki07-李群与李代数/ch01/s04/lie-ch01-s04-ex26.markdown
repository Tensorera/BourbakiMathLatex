## 题面

**第 26 题**

第 4 节的约定除非另有说明均有效。

令$\mathbf{G}$为一个群，令$(\mathbf{H}_n)_{n\geqslant 1}$为$\mathbf{G}$的子群递减序列；设$\mathbf{H}_1 = \mathbf{G}$，并且若记$(x,y) = xyx^{-1}y^{-1}$，则关系$x\in \mathrm{H}_i,y\in \mathrm{H}_j$蕴含$(x,y)\in \mathrm{H}_{i + j}$。

**(a)** 令$G_{i} = H_{i}/H_{i+1}$；证明$G_{i}$为交换的，并且映射$x, y \mapsto (x, y)$在取商后定义了从$G_{i} \times G_{j}$到$G_{i+j}$的 Z-双线性映射。

**(b)** 令$\mathrm{gr}(\mathbf{G}) = \sum_{i=1}^{\infty} \mathbf{G}_i$，并将 (a) 中定义的映射$\mathbf{G}_i \times \mathbf{G}_j \to \mathbf{G}_{i+j}$按线性延拓为从$\mathrm{gr}(\mathbf{G}) \times \mathrm{gr}(\mathbf{G})$到$\mathrm{gr}(\mathbf{G})$的 Z-双线性映射。证明$\mathrm{gr}(\mathbf{G})$关于此映射是李 Z-代数（验证 Jacobi 恒等式时，使用下列公式：

$$
((x, y), z ^ {y}) \cdot ((y, z), x ^ {z}) \cdot ((z, x), y ^ {x}) = e \quad x, y, z \text {   in   } G,
$$

其中$x^{y}$表示$yxy^{-1}$，$e$表示 G 的单位元）。

**(c)** 若存在$n$使得$\mathrm{H}_n = \{e\}$，证明$\operatorname{gr}(G)$是幂零李 $\mathbf{Z}$-代数。

## 解答

---
