## 题面

设 $\Delta = \det (\alpha_{ij})$ 是一个 $n$ 阶矩阵的行列式；对于

$$
1 \leqslant i \leqslant n - 1
$$

和 $1 \leqslant j \leqslant n - 1$ ，我们记作

$$
\beta_ {i j} = \left| \begin{array}{c c} \alpha_ {\mathbf {1} j} & \alpha_ {\mathbf {1}, j + \mathbf {1}} \\ \alpha_ {i + \mathbf {1}, j} & \alpha_ {i + \mathbf {1}, j + \mathbf {1}} \end{array} \right|.
$$

证明 n - 1 阶行列式 $\det(\beta_{ij})$ 等于

$$
\alpha_ {1 2} \alpha_ {1 3} \dots \alpha_ {1, n - 1} \Delta .
$$

## 解答

以 $C_j$ 表示原矩阵的第 $j$ 列。形成新矩阵，以 $C_1$ 为首列，其后用 $D_j=\alpha_{1j}C_{j+1}-\alpha_{1,j+1}C_j$，$1\le j<n$。变换矩阵上三角，行列式为 $\alpha_{11}\alpha_{12}\cdots\alpha_{1,n-1}$。另一方面，新矩阵的首行在首项以后都为零，后 $n-1$ 列的下方子矩阵正是 $(\beta_{ij})$。故
$$
\alpha_{11}\det(\beta_{ij})=\alpha_{11}\alpha_{12}\cdots\alpha_{1,n-1}\Delta.
$$
先令所有 $\alpha_{ij}$ 为独立的整系数不定元，便可在整环中消去 $\alpha_{11}$。所得多项式恒等式可在任意交换环特化，故不要求原来的 $\alpha_{11}$ 可逆或非零。

---
