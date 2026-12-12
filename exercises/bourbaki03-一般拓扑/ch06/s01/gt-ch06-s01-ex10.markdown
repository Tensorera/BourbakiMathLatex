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

**(a)** 将关系视为有限无向简单图。从 $a$ 出发，每步若尚未到达度为一的点，就在度为二的点沿不是来边的另一边继续。不能先重复一个顶点，因为此前经过的内部顶点已有来边和去边，第三次关联需要不同的新边，而 $a$ 只有起边。因此有限步后必到达 $b$，路径走遍含 $a$、$b$ 的分支。原题在全体 $M$ 上的结论需要额外假设该图连通。反例是取边 $ab$ 及不相交的一个三角形，每个点仍恰有题定度数。一般在 $a,b$ 的路径分支外还可有若干循环分支。

**(b)** 以原顶点次序取分段线性参数化 $P,Q:[0,1]\to\mathbf R^n$，令 $h,k$ 为其最后坐标。在参数正方形中考察
\[
D=\{(s,t):h(s)=k(t)\}.
\]
每个由两参数的分段点切出的矩形上，两函数都严格单调仿射，故 $D$ 在其中是一段直线、单点或空集。于是 $D$ 是有限折线图。高度 $0$ 和 $1$ 分别只出现于 $(0,0)$ 和 $(1,1)$，这两点各有一条入射边。任何其余点的两个参数不可能同时为原顶点参数，因为内点顶点的高度两两不同。因此至少一个参数函数在该点附近严格单调并有连续分段线性逆；将等高条件对该参数解出，表明 $D$ 局部是一条无端点的折线，度数为二。

由 (a) 的路径分支结论，$D$ 有一条从 $(0,0)$ 到 $(1,1)$ 的分段线性路径 $(s(v),t(v))$。两个坐标都连续地从 $0$ 到 $1$，因而各自满射。故 $P(s(v)),Q(t(v))$ 是所需的分段线性满射，等高由 $D$ 的定义保证。路径可能不经过 $D$ 的其他分支，但各坐标仍满射，故不影响结论。用原始参数而非几何交点辨认边时，不必额外使用 (iii)。

**(c)** 记 $H=\mathbf R^{n-1}\times\{0\}$，选不同的 $a,b\in K\cap H$。对 $j\ge1$，$K$ 的 $1/j$ 开邻域连通，因为它是由均与连通集 $K$ 相交的开球所成的并。由第 6 题，在其中连结 $a,b$ 得一条折线。可先细分再稍微扰动有限多个内部顶点，使其高度非零且两两不同，并保证折线仍在同一开邻域内（折线像紧，与开邻域的补有正距离）。若原折线只有一条边，先插入一个内部顶点。于是折线与 $H$ 的相交参数有限，依次记交点为 $a=z_{j,0},z_{j,1},\ldots,z_{j,l_j}=b$。

在相邻两个零高度之间，折线严格位于 $H$ 的同一侧；高度绝对值有唯一最大顶点。沿这段折线从两端分别走到该顶点，所得两条路径在同一最大高度结束。若在下方，改用相反的高度。归一化最大高度为 $1$，应用 (b) 的同时等高参数化。将两路径对应点相减，得到 $H$ 内的一条连续曲线，连接 $z_{j,i}-z_{j,i+1}$ 到 $0$，且全在 $K-K$ 的 $2/j$ 邻域中。

令 $d_j=\max_i\|z_{j,i}-z_{j,i+1}\|$。若有子序列上 $d_j$ 有正下界，从该子序列中对达到最大值的相应曲线像取 Hausdorff 收敛子序列。极限位于 $(K-K)\cap H$，包含 $0$ 及一个与 $0$ 有正距离的点，并且连通。若没有这样的子序列，$d_j\to0$；改对有限点集 $\{z_{j,i}\}_i$ 取 Hausdorff 收敛子序列。其极限位于 $K\cap H$，包含 $a,b$，且因这些有限集都有步长 $\le d_j$ 的链贯通而连通。平移该极限集减去 $a$ 就给出 $(K-K)\cap H$ 中的所求集合。

这里所有紧集在固定闭球中，故有 Hausdorff 收敛子序列，可通过逐级有限网作对角抽取得到。若任一上述极限不连通，可分为两个距离为正的非空紧集；充分靠后的近似集被装入这两部分互不相交的窄邻域并同时遇到二者。这与近似集连通、或其有限链步长趋零，分别矛盾。

---
