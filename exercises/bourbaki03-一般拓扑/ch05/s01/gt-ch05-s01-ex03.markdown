## 题面

证明群 $\mathbf{T}$ 代数同构于乘积 $\mathbf{R} \times (\mathbf{Q}/\mathbf{Z})$（在 $\mathbf{R}$ 中取一个适当的哈梅尔基）。由此推出：存在 $\mathbf{R}$ 上的一个豪斯多夫拓扑，它与群结构相容，与通常拓扑不可比较，并且 $\mathbf{R}$ 关于它是预紧的。

## 解答

取含 $1$ 的 $\mathbb Q$-Hamel 基，令 $V$ 为其他基向量张成的子空间。$\mathbb R=\mathbb Q1\oplus V$ 且 $\mathbb Z\subset\mathbb Q1$，故
$\mathbb R/\mathbb Z\simeq V\oplus(\mathbb Q/\mathbb Z)$。删去一个向量后无限 Hamel 基的基数未变，故 $V\simeq \mathbb R$（作为加法群）。

由此得单射群同态 $\mathbb R\hookrightarrow\mathbb T$。沿它拉回紧圆周的拓扑，得到 Hausdorff、预紧的群拓扑（紧群的子群预紧）。若拉回拓扑较粗，该单射会是连续特征标；实直线的连续圆周特征标只可能是 $t\mapsto at\bmod\mathbb Z$，没有单射者。这个形式可在零附近取连续实值提升，用小邻域内的加法和连续性得局部线性，再用整数倍扩到全体。反方向若通常拓扑更粗，通常 $\mathbb R$ 会是预紧群的连续同态像，因而预紧，但有限多个有界区间的平移不能覆盖 $\mathbb R$。故两拓扑不可比较。

---
