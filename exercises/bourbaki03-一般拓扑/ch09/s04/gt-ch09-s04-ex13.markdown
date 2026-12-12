## 题面

¶ 设 $(\mathbf{X}_{t})_{t\in I}$ 是豪斯多夫拓扑空间组成的一个不可数族，其中每个空间都不止含一个点。对每个 $t\in I$ ，设 $a_{t}$ 与 $b_{t}$ 是 $\mathbf{X}_{t}$ 的两个不同的点。设 $\mathbf{X}$ 是积空间 $\prod_{t\in I}\mathbf{X}_{t}$ ，并设 Y 是 X 中由这样的点 $(x_{t})_{t\in I}$ 组成的子空间：除去一个可数的指标集外，均有 $x_{t}=a_{t}$ ；又设 b 是 X 的点 $b_{t}$ 。

在积空间 $\mathbf{X} \times \mathbf{Y}$ 中，设 $\mathbf{A}$ 是 $\mathbf{Y} \times \mathbf{Y}$ 的对角线，并设 $\mathbf{B}$ 是集 $\{b\} \times \mathbf{Y}$ 。证明 $\mathbf{A}$ 与 $\mathbf{B}$ 是闭集，并且不存在开集对 $\mathbf{U}, \mathbf{V}$ （在 $\mathbf{X} \times \mathbf{Y}$ 中），满足 $\mathbf{A} \subset \mathbf{U}, \mathbf{B} \subset \mathbf{V}$ 以及 $\mathbf{U} \cap \mathbf{V} = \emptyset$ 。[设 $\mathbf{U}, \mathbf{V}$ 是两个开集，满足 $\mathbf{A} \subset \mathbf{U}$ 与 $\mathbf{B} \subset \mathbf{V}$ ；证明存在一个递增序列 $(\mathbf{H}_n)$ （由 $\mathbf{I}$ 的可数子集组成），使得：若 $x_n$ 表示 $\mathbf{Y}$ 中这样的点——其指标 $i \in \mathbf{H}_n$ 的每个坐标等于 $b_i$，而其指标 $i \notin \mathbf{H}_n$ 的每个坐标等于 $a_i$ ——则点 $(x_{n+1}, x_n)$ 属于 $\mathbf{V}$ （对每个整数 $n$ ）；证明序列 $(x_{n+1}, x_n)$ 趋于 $\mathbf{A}$ 的一个点，并由此推出 $\mathbf{U} \cap \mathbf{V} \neq \emptyset$ 。]

由此构造一个非正规的连通拓扑环的例子。

并由此推出：由豪斯多夫拓扑空间组成的一个不可数族（其中每个空间至少有两个不同的点）的积不可能是完全正规的（在诸 $X_{t}$ 都是两个点的离散空间时利用上述结果）。

## 解答

$A$ 是 $X$ 的对角线与 $X\times Y$ 的交，故闭；$B$ 也闭，因为 $\{b\}$ 闭。$b$ 在不可数多个坐标异于 $a_t$，故 $b\notin Y$，两集不交。给定其开邻域 $U,V$，以 $H_0=\varnothing$ 起步，令 $x_n$ 在 $H_n$ 上为 $b_t$、其余为 $a_t$。$(b,x_n)\in V$，故可取含它而在 $V$ 内的基本乘积邻域，其中第一坐标只约束一个有限指标集 $F_n$。取 $H_{n+1}=H_n\cup F_n$，则 $(x_{n+1},x_n)\in V$，因为第一坐标在 $F_n$ 上与 $b$ 相同。令 $H=\bigcup_n H_n$，可数，故在 $H$ 上等于 $b_t$ 而其余等于 $a_t$ 的点 $x$ 属于 $Y$。由逐坐标最终恒定，$(x_{n+1},x_n)\to(x,x)\in A$，所以 $U$ 遇到 $V$。

取每个因子为通常实数环，$a_t=0,b_t=1$。如此所得可数支撑子空间 $Y$ 是乘积环的子环，$X\times Y$ 是拓扑环，而且路径连通：每个点可由逐坐标乘实参数 $s\in[0,1]$ 与零相连，这条路径在 $Y$ 中仍有可数支撑。上述论证说明该环非正规。

任意题给不可数乘积含子空间 $\prod_t\{a_t,b_t\}$，同胚于二点离散立方体 $2^I$。把 $I$ 分为两个都与 $I$ 等势的集合后，可将 $2^I$ 写为 $2^I\times2^I$；取第二个因子的可数支撑子空间，便得到一个刚证明非正规的子空间（这里用的是二点离散因子版本）。所以原乘积不完全正规。

---
