## 题面

**第 21 题**

令 A 为离散赋值环（《交换代数》第 VI 章，§3，第 6 项），m 为其极大理想，γ 为 m 的一个生成元，K 为 A 的分式域。令 G 为群 SL(2,K)，B 为 G 的子群，由矩阵 $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$ 组成，其中 $a, b, d \in A$ 且 $c \in m$（其中 ad - bc = 1）；令 N 为由属于 G 且每行每列恰有一个非零元素的矩阵组成的子群。

**a)** 证明 $\mathrm{T} = \mathrm{B} \cap \mathrm{N}$ 在 $\mathbb{N}$ 中正规，且 $\mathrm{W} = \mathrm{N} / \mathrm{T}$ 是由矩阵的类 $s$ 和 $s'$（分别为 $\left( \begin{array}{cc}0 & 1\\ -1 & 0 \end{array} \right)$ 和 $\left( \begin{array}{cc}0 & \gamma \\ -\gamma^{-1} & 0 \end{array} \right)$）生成的无限二面体群。

**b)** 证明 $(G, B, N, S)$（其中 $S = \{s, s'\}$）是一个 Tits 系统。

**c)** 令 $\mathbf{H} = \mathbf{SL}(2, \mathbf{A})$ 为 G 的子群，由系数属于 A 的矩阵组成。证明 $(\mathbf{H}, \mathbf{B} \cap \mathbf{H}, \mathbf{N}, \{s\})$ 是一个 Tits 系统。与习题 18 e) 比较。

**d)** 令 $\hat{\mathbf{A}}$ 为 $\mathbf{A}$ 的完备化，令 $\hat{\mathbf{G}},\hat{\mathbf{B}},\hat{\mathbf{N}},\hat{\mathbf{T}}$ 为如上定义但将 $\mathbf{A}$ 替换为 $\hat{\mathbf{A}}$ 得到的群。证明 $\mathbf{G}$ 到 $\hat{\mathbf{G}}$ 的嵌入定义了一个同构，将建筑 $\mathbf{I}$（与 $(\mathbf{G},\mathbf{B})$ 相关）映到建筑 $\hat{\mathbf{I}}$（与 $(\hat{\mathbf{G}},\hat{\mathbf{B}})$ 相关）（习题 10）。令 $(\mathbf{I},\mathfrak{U})$（分别为 $(\hat{\mathbf{I}},\hat{\mathfrak{U}})$）为与 $(\mathbf{G},\mathbf{B},\mathbf{N})$（分别为 $(\hat{\mathbf{G}},\hat{\mathbf{B}},\hat{\mathbf{N}})$）相关的结构建筑（习题 12）：证明 $j(\mathfrak{U})\subset \hat{\mathfrak{U}}$，但 $j(\mathfrak{U})\neq \hat{\mathfrak{U}}$（若 $\mathbf{A}\neq \hat{\mathbf{A}}$）（注意，公寓 $\hat{\mathfrak{U}}$（分别为 $\mathfrak{U}$）与 $\mathbf{T}$（分别为 $\hat{\mathbf{T}}$）在 $\mathbf{G}$（分别为 $\hat{\mathbf{G}}$）下的共轭子群一一对应）。

## 解答

---
