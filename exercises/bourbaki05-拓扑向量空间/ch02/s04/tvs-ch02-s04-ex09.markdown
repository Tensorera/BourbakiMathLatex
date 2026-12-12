## 题面

设 E 与 F 是两个向量空间，各带其最细局部凸拓扑。

**a)** 证明：若 E 与 F 各有可数基，则 $E \times F$ 到局部凸空间 G 中的每个双线性映射都是连续的（利用 Du Bois-Reymond 定理，FVR, V, 第 53 页, 习题 8）。

**b)** 若空间 E、F 之一有一个基数等于连续统之基数的基，证明：$E \times F$ 上存在一个不连续的双线性型。（化归到 $E = R^{(N)}$、$F = R^{N}$ 的情形，于是 F 可等同于 $E^{*}$，且 $E \times F$ 上的双线性型与 $E^{*}$ 到自身的线性映射一一对应；然后考察 $E^{*}$ 的恒等映射，并注意在 $R^{N}$ 中，乘积拓扑下的紧集不可能是吸收的。）

## 解答

**a)** 取基 $(e_i),(f_j)$。给目标的连续半范数 $r$，令 $a_{ij}=r(B(e_i,f_j))$。选
$$
\alpha_i=\max(1,a_{i1},\ldots,a_{ii}),\qquad
\beta_j=\max\bigl(\{1\}\cup\{a_{ij}/\alpha_i:i<j\}\bigr).
$$
则 $a_{ij}\le\alpha_i\beta_j$。因此对有限支撑系数，
$$
r(B(x,y))\le\left(\sum_i\alpha_i|x_i|\right)\left(\sum_j\beta_j|y_j|\right).
$$
两因子为各自最细局部凸拓扑的连续半范数，故得到联合连续性。

**b)** 另一个空间须无穷维；若它有限维，任意双线性型都是由有限个该方向的坐标函数和另一空间上的连续线性型组成的有限和，必连续。在所需维数下，可在两空间分别取同构于 $\mathbf R^{(\mathbf N)}$、$\mathbf R^{\mathbf N}$ 的子空间。后者的 Hamel 维数为连续统：其基数已至多为连续统，而不同 $t\in\mathbf R$ 的向量 $(1,t,t^2,\ldots)$ 由 Vandermonde 行列式线性无关。可以先在子空间上构造双线性型再沿代数投影延拓，故只须处理评价配对
$$
B((x_n),(y_n))=\sum_nx_ny_n .
$$
若联合连续，存在零邻域 $U,V$ 使配对绝对值在 $U\times V$ 上 $\le1$。每个 $n$ 可取 $\delta_n>0$ 使 $\delta_ne_n\in U$，从而 $V\subset\prod_n[-1/\delta_n,1/\delta_n]$。该盒不吸收 $\mathbf R^\mathbf N$，因为序列 $(n/\delta_n)$ 没有任何正倍落在其中，矛盾。

---
