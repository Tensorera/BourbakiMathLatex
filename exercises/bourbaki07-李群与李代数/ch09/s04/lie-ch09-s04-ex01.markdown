## 题面

**第 1 题**

取 G 为群 $\mathbf{SU}(n,\mathbf{C})$ 或 $\mathbf{U}(n,\mathbf{H})$ 之一；把 $g_{C}$ 相应地与 $\mathfrak{sl}(n,\mathbf{C})$ 或 $\mathfrak{sp}(2n,\mathbf{C})$ 等同，参见~§3，节 4 及习题 3。我们采用第 VIII 章，§13，节 1 与节 3 的记号，其中 k=C。

**a)** 证明 G 中由复系数对角矩阵组成的子群 T 是一个极大环面，且 $\mathrm{L}(\mathrm{T})_{(\mathbf{C})} = \mathfrak{h}$。

**b)** 把 X(T) 与 $\mathfrak{h}^*$ 的一个子群等同起来（借助同态 $\delta$）。证明线性形式 $\varepsilon_i$ 与支配权 $\varpi_j$ 都属于 X(T)。若 $t = \mathrm{diag}(t_1, \ldots, t_n) \in \mathrm{T}$，则 $\varepsilon_i(t) = t_i$ 且 $\varpi_j(t) = t_1 \ldots t_j$（对 $1 \leq i, j \leq n$）。

**c)** 由 b) 给出群 $\mathbf{SU}(n,\mathbf{C})$ 与 $\mathbf{U}(n,\mathbf{H})$ 单连通（参见~§3，习题 4 与 6）这一事实的另一证明。

## 解答

a) 在 \(\mathrm{SU}(n)\) 中，对角群是行列式为 \(1\) 的单位对角矩阵，实维数 \(n-1\)；在 \(U(n,\mathbb H)\) 中取复数单位对角元，实维数 \(n\)。两者均为环面，且各自达到 \(A_{n-1},C_n\) 的秩，故极大。其复化 Lie 代数在标准 \(\mathfrak{sl}_n,\mathfrak{sp}_{2n}\) 表示中分别为对角无迹及对角成对相反的 Cartan \(\mathfrak h\)。

b) \(\epsilon_i\) 来自显然的字符 \(t\mapsto t_i\)，而 \(\varpi_j=\epsilon_1+\cdots+\epsilon_j\) 来自字符 \(\prod_{i\le j}t_i\)，微分即该权。在 \(A_{n-1}\) 中 \(j=n\) 时乘积恒 \(1\)，是零权，基本权只到 \(n-1\)。

c) 对连通半单紧群，根格与权格之间的字符格若等于整个权格，则群单连通（对偶即指数核由全部结点向量生成，no. 6）。由 b) 所有基本权均为字符，故字符格就是权格，得结论。

---
