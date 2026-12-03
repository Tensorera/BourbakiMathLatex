## 题面

计算行列式

$$
\Delta_ {n} = \left| \begin{array}{c c c c c} a _ {1} + b _ {1} & b _ {1} & b _ {1} & \ldots & b _ {1} \\ b _ {2} & a _ {2} + b _ {2} & b _ {2} & \ldots & b _ {2} \\ \cdot & \cdot & \cdot & \cdot & \cdot \\ b _ {n} & b _ {n} & b _ {n} & \ldots & a _ {n} + b _ {n} \end{array} \right|
$$

（将 $\Delta_{n}$ 用 $\Delta_{n-1}$ 表出）。

## 解答

写矩阵为 $D+b\mathbf1^{\,t}$，其中 $D=\operatorname{diag}(a_1,\ldots,a_n)$，$b$ 是列向量。按列展开时，若取两个 $b$ 列，所得项为零。若只在第 $i$ 列取 $b$，该项恰为 $b_i\prod_{j\ne i}a_j$，所以
$$
\Delta_n=\prod_{j=1}^n a_j+\sum_{i=1}^n b_i\prod_{j\ne i}a_j
=a_n\Delta_{n-1}+b_n\prod_{j<n}a_j.
$$
初值为 $\Delta_1=a_1+b_1$。

---
