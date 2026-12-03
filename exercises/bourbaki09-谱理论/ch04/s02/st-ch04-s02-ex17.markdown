## 题面

除另有说明外，在本节的各习题中，E 表示一个复希尔伯特空间。

**a)** 设 $n \in \mathbf{N}$。设 E 是维数为 $n$ 的希尔伯特空间，$u \in \mathcal{L}(\mathrm{E})$ ，并设 $x \in \mathrm{E}$ 是范数为 1 的向量且满足 $u(x) = 0$。对每个范数为 1 的向量 $y \in \mathrm{E}$ ，我们用 $\Delta_u(y)$ 表示在 $y^\circ$ 上由 $z \mapsto \langle z | u(z) \rangle$ 定义的二次形式的判别式。

对每个范数为 1 的 $y \in E$ ，我们有 $|\langle x | y \rangle|^{2} \Delta_{u}(x) = \Delta_{u}(y)$ 。（注意，$\Delta_{u}(y) = \langle a | \bigwedge u^{n-1}(a) \rangle / \langle a | a \rangle$ 对空间 $\bigwedge^{n-1} y^{\circ} \subset \bigwedge^{n-1} E$ 的每个非零元素 a 成立，其中空间 $\bigwedge^{n-1} E$ 赋有其典范希尔伯特结构，参见 EVT, V, p.33；然后分别在 x 与 y 正交以及 x = y 的情形验证该公式。）

**b)** 设 A 是复系数的 $(n,n)$ 型矩阵，满足 ${}^{t}\overline{A}=A$ 。对每个满足 $1\leqslant i\leqslant n$ 的整数 i，用 $A_{i}$ 表示 $(n-1,n-1)$ 型的、通过删除 A 的第 $i$ 行与第 $i$ 列所得的矩阵。设 $(e_{1},\ldots,e_{n})$ 是 $C^{n}$ 的、赋有其典范希尔伯特结构且由 A 的特征向量组成的标准正交基，并用 $\lambda_{i}$ 表示 u 相应于 $e_{i}$ 的特征值。记 $e_{i}=(e_{i,j})_{1\leqslant j\leqslant n}$ 。

对所有 $(i,j)$ ，我们有

$$
\left| e _ {i, j} \right| ^ {2} \prod_ {k \neq i} \left(\lambda_ {i} - \lambda_ {k}\right) = \det \left(\lambda_ {i} - A _ {j}\right).
$$

（化归到 $\lambda_{i}=0$ 的情形，然后把上一问题应用于空间 $C^{n}$ 、自同态 $u\colon y\mapsto Ay$ 以及向量 $x=e_{i}$ 。）

## 解答

a) 需补 $u^*x=0$（例如 $u$ 自伴）。仅 $ux=0$ 时，取 $u=\begin{pmatrix}0&1\\0&1\end{pmatrix}$、$x=e_1$、$y=(e_1+e_2)/\sqrt2$。在 $y^\perp$ 上的压缩为零，而 $\Delta_u(x)=1$，故所称等式失败。补上条件后，$u$ 以 $0\oplus B$ 分块，其中 $B$ 作用于 $x^\perp$。若 $\operatorname{rank}B<n-1$，各所需外幂均为零；否则 $\bigwedge^{n-1}u$ 为在直线 $\bigwedge^{n-1}x^\perp$ 上乘 $\det B$ 的投影倍数。该直线与 $\bigwedge^{n-1}y^\perp$ 两单位生成向量的内积模等于 $|\langle x,y\rangle|$（取正交基的外积或用余子式展开）。代入题给压缩判别式的外积公式即得。

b) 对自伴矩阵 $\lambda_i1-A$ 及其核中的 $e_i$ 应用 a)，另取 $y$ 为第 $j$ 个坐标单位向量。两压缩的行列式分别为 $\prod_{k\ne i}(\lambda_i-\lambda_k)$ 和 $\det(\lambda_i1-A_j)$。结论包括重特征值情形，此时两边均为零。

---
