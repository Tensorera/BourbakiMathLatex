## 题面

\* a) 设 M 是有限集，R $x, y$ 是 M 的元素 x, y 之间的一个对称关系。假设 M 中存在两个不同的元素 a, b，它们具有下列性质：存在 x ≠ a 与 y ≠ b，使得 x（相应地 y）是使 R $a, z$ （相应地 R $b, z$ ）为真的唯一的元素 z ∈ M；并且对 M 中每个异于 a 与 b 的 t，使 R $t, z$ 为真的所有 z ∈ M 组成的集是一个由两个都异于 t 的元素组成的集。证明：在这些条件下，存在一个双射 i → x\_i （从 N 的区间 [o, n] 到 M 上），使得 x\_0 = a，x\_n = b，并且对 i ≤ i ≤ n，R $x_{i-1}, x_i$ 为真（对 i 用归纳法定义 x\_i）。

b) 在 $\mathbf{R}^n$ （ $n \geqslant 2$ ）中——把它与 $\mathbf{R}^{n-1} \times \mathbf{R}$ 等同起来——设 $\mathbf{L}$ 与 $\mathbf{L}'$ 是两条折线，分别由序列 $(\boldsymbol{x}_i)_{0 \leqslant i \leqslant p}$ 与 $(\boldsymbol{x}_j')_{0 \leqslant j \leqslant q}$ 定义，且具有下列性质：(i) 若记 $\boldsymbol{x}_i = (\boldsymbol{y}_i, z_i)$ ，$\boldsymbol{x}_j' = (\boldsymbol{y}_j', z_j')$ ，则我们有 $z_0 = z_0' = 0$ ，$z_p = z_q' = 1$ ，且 $0 < z_i < 1$ 对 $1 \leqslant i \leqslant p - 1$ 成立，$0 < z_j' < 1$ 对 $1 \leqslant j \leqslant q - 1$ 成立；(ii) $p + q - 2$ 个数 $z_i, z_j'$ （ $1 \leqslant i \leqslant p - 1$ ，$1 \leqslant j \leqslant q - 1$ ）两两不同；(iii) $\mathbf{L}$ （相应地 $\mathbf{L}'$ ）的两条不同的边至多有一个公共点[这个点可以是、也可以不是诸 $\boldsymbol{x}_i$ （相应地 $\boldsymbol{x}_j'$ ）之一]。证明：存在两个满射的分段线性映射（习题 6）$\boldsymbol{u}$ ： $\mathbf{I} \to \mathbf{L}$ ，$\boldsymbol{u}'\colon \mathbf{I} \to \mathbf{L}'$ ，其中 $\mathbf{I}$ 是区间 $[0, 1]$ （ $\mathbf{R}$ 中的），使得：若记 $\boldsymbol{u}(t) = (\boldsymbol{v}(t), \zeta(t))$ ，$\boldsymbol{u}'(t) = (\boldsymbol{v}'(t), \zeta'(t))$ （ $t \in \mathbf{I}$ ），则我们有 $\zeta(t) = \zeta'(t)$ （对一切 $t \in \mathbf{I}$ ），

$$
\zeta (\mathrm{o}) = \zeta^ {\prime} (\mathrm{o}) = \mathrm{o} \quad \text { and } \quad \zeta (\mathrm{i}) = \zeta^ {\prime} (\mathrm{i}) = \mathrm{i}.
$$

[设 $(a_{k})_{1\leqslant k\leqslant p + q - 2}$ 是由异于 o 与 i 的诸 $z_{i}$ 与诸 $z_j^{\prime}$ 组成的严格递增序列，并令 $a_0 = 0$ ，$a_{p + q - 1} = \mathrm{i}$ ；设 $\mathbf{B}_i$ 表示由满足下列条件的所有 $\pmb {x} = (\pmb {y},z)\in \mathbb{R}^n$ 组成的集：

$$
a _ {i - 1} \leqslant z \leqslant a _ {i} \quad (\mathrm{I} \leqslant i \leqslant p + q - \mathrm{I});
$$

设 $\mathfrak{M}$ 表示所有偶 $\gamma = (\mathrm{C},\mathrm{C}^{\prime})$ 组成的集，其中 $\mathrm{C}$ （相应地 $\mathrm{C}'$ ）是同一个 $\mathbf{B}_i$ 与 $\mathbf{L}$ （相应地 $\mathbf{L}'$ ）的一条边的交，且 $\mathbf{C}$ 与 $\mathbf{C}'$ 都不由单独一个点组成；又设 $\mathbf{R}\wr \alpha, \beta\wr$ 表示元素 $\alpha, \beta$ （ $\mathfrak{M}$ 的）之间的下述关系：“ $\alpha \neq \beta$ ；若 $\alpha = (\mathrm{C}_1,\mathrm{C}_1')$ ，$\beta = (\mathrm{C}_2,\mathrm{C}_2')$ ，则 $\mathrm{C}_1 \cap \mathrm{C}_2$ 与 $\mathrm{C}_1' \cap \mathrm{C}_2'$ 都非空，其中之一由单独一个点组成，而且若这个点不是诸 $x_i$ （相应地 $x_j'$ ）之一，则 $\mathrm{C}_1$ 与 $\mathrm{C}_2$ （相应地 $\mathrm{C}_1'$ 与 $\mathrm{C}_2'$ ）都含于 $\mathbf{L}$ （相应地 $\mathbf{L}'$ ）的同一条边中。证明 $a$ ) 可应用于关系 $\mathbf{R}.$ ]

c) 在 $\mathbf{R}^n$ 中（把它与 $\mathbf{R}^{n-1} \times \mathbf{R}$ 等同起来），设 $\mathbf{K}$ 是连通紧集，使得 $\mathbf{K} \cap (\mathbf{R}^{n-1} \times \{\mathbf{o}\})$ 至少含两个不同的点。证明：若 $\mathbf{K}' = \mathbf{K} - \mathbf{K}$ （即所有 $x - y$ 组成的集，其中 $x \in \mathbf{K}$ 且 $y \in \mathbf{K}$ ），则 $\mathbf{K}' \cap (\mathbf{R}^{n-1} \times \{\mathbf{o}\})$ 含有一个不由单独一个点组成的连通集。[利用 b)，并应用第 II 章，§ 4 的命题 6 与习题 15。]

## 解答

---
