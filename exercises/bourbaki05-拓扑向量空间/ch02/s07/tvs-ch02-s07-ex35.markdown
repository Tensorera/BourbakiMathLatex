## 题面

设 I 是一个不可数集，记 $E = R^{(I)}$ ，$E' = E \times R$ 。用 $(e_{\alpha})_{\alpha \in I}$ 表示 E 的典范基，并设 s 是 $(0, 1)$ （$E'$ 的元素）。在 E 与 $E'$ 之间定义一个分离对偶，即令 $\langle e_{\alpha}, e_{\beta} \rangle = \delta_{\alpha\beta}, \langle e_{\alpha}, s \rangle = 1$ （对所有 $\alpha \in I$ ）。设 C 是 E 中的尖锥 $R_{+}^{I}$ 。a) 证明：由 $\sigma(E, E')$ 与 E 上的范数 $p(x) = \sum_{\alpha \in I} |x_{\alpha}|$ 在 C 上诱导的拓扑重合。

**b)** 证明：由 $\sigma(\mathrm{E},\mathrm{E}^{\prime})$ 在 C 上诱导的一致结构不是可度量化的。

## 解答

在 $E=\mathbf R^{(I)}$ 内，$C$ 应理解为 $E$ 中有限支撑的非负向量。

**a)** $E'$ 的弱坐标由有限多个取坐标的线性型与总和 $s(x)=\sum_i x_i$ 张成。这些线性型均对 $\ell^1$ 范数连续。反过来，固定 $x\in C$，令 $F$ 为其有限支撑。对 $y\in C$，
$$
\|y-x\|_1=\sum_{i\in F}|y_i-x_i|+\sum_{i\notin F}y_i
\le 2\sum_{i\in F}|y_i-x_i|+|s(y)-s(x)|.
$$
因此范数邻域包含由有限个弱坐标给出的邻域。两拓扑在 $C$ 上相同。

**b)** 若弱诱导一致结构可度量化，则有可数个基本邻近关系。每个关系可再缩为只控制有限个弱线性型差值的关系。除总和坐标外，这些线性型总共只涉及 $I$ 的某个可数子集 $J$。选 $i,j\in I\setminus J$ 且 $i\ne j$。$e_i,e_j$ 在所有这些线性型下取值相等，故属每个所选邻近关系。但第 $i$ 坐标能在弱一致结构中分开该点对，矛盾。

---
