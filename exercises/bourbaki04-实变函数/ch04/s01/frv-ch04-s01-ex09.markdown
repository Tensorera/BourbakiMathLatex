## 题面

\* 
设 I 是 $\mathbf{R}$ 中的一个区间，$t_0$ 是 I 的一点，S 是 E 中半径 $r$ 、中心 $\mathbf{x}_0$ 的球，G 是由 $\mathrm{I} \times \mathrm{S}$ 到 E 中的有界映射所成的赋范空间，其中一个映射 $\mathbf{f}$ 的范数 $\| \mathbf{f} \|$ 是 $\| \mathbf{f}(t, \mathbf{x}) \|$ 在 $\mathrm{I} \times \mathrm{S}$ 上的上确界。对每个 $M > 0$ ，设 $\mathrm{G}_{\mathrm{M}}$ 是 G 中的球 $\| \mathbf{f} \| \leqslant \mathrm{M}$ 。设 L 是 G 中由 $\mathrm{I} \times \mathrm{S}$ 到 E 中的利普希茨映射所成的子集；对每个函数 $\mathbf{f} \in \mathrm{L} \cap \mathrm{G}_{\mathrm{M}}$ ，设 $\mathbf{u} = \mathrm{U}(\mathbf{f})$ 是方程 $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ 的满足 $\mathbf{u}(t_0) = \mathbf{x}_0$ 的积分，它取值于 S，且定义在交 $\mathrm{J}_{\mathrm{M}}$ 上，这个交是 I 与区间

$$
\left] t _ {0} - \frac {r}{\mathbf {M}}, t _ {0} + \frac {r}{\mathbf {M}} \right[ \text {(th. 1).}
$$

a) 设 $(\mathbf{f}_{n})$ 是属于 $L \cap G_{M}$ 的函数序列；若 $f_{n}$ 在 $I \times S$ 上一致收敛于函数 f，则序列 $\mathbf{u}_{n} = \mathrm{U}(\mathbf{f}_{n})$ 在由 $J_{M}$ 到 E 中的有界映射所成的空间 F 中的每个聚点（关于紧收敛拓扑）都是 $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ 的取值 $x_{0}$ 于点 $t_{0}$ 的积分。反之，$\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ 的每个定义在 $J_{M}$ 上且满足 $\mathbf{v}(t_{0}) = \mathbf{x}_{0}$ 的积分 v，也是某个方程 $\mathbf{x}' = \mathbf{g}(t, \mathbf{x})$ 的积分，其中 g 是利普希茨的并且在 G 中任意接近于 f（考虑方程

$$
\mathbf {x} ^ {\prime} = \mathbf {f} _ {n} (t, \mathbf {x}) + \mathbf {v} ^ {\prime} (t) - \mathbf {f} _ {n} (t, \mathbf {v} (t))).
$$

b) 进一步假设 E 是有限维的。证明：若 $f \in G_{M}$ 满足引理 1 的假设，则对每个 $t \in J_{M}$ ，$H(t)$ ——即 $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ 的取值 $x_{0}$ 于点 $t_{0}$ 的那些积分在点 t 处的值所成之集——是紧连通集（要看出 $H(t)$ 是闭的，用阿斯科利定理；要看出它是连通的，用 a)：若 $x_{1}, x_{2}$ 是 $H(t)$ 的两点且 $\varepsilon > 0$ 任意，证明存在一个连通集 $\Phi$ （由属于 $L \cap G_{M}$ 的函数 g 组成），使得 $\|f - g\| \leqslant \varepsilon$ 对每个函数 $g \in \Phi$ 成立，并且诸函数 $U(\mathbf{g})$ 在点 t 处的值所成之集是连通的且包含 $x_{1}$ 与 $x_{2}$ 。最后沿一个比 $R_{+}$ 中 0 的邻域滤子更细的超滤子过渡到极限来完成证明）。

## 解答

**a)** 局部一致的聚点可在每个含 $t_0$ 的紧时间区间上，沿子网由 $u_n$ 取得。由 $\|u_n(t)-x_0\|\le M|t-t_0|$，极限仍在 $S$，且同为 $M$-Lipschitz。空间连续性（在紧时间区间上对极限轨迹附近一致）及 $f_n\to f$ 一致，允许在积分方程中取极限。反向则令
$$
g_n(t,x)=f_n(t,x)+f(t,v(t))-f_n(t,v(t)),\qquad t\in J_M .
$$
加项对时间是规则的，空间 Lipschitz 常数与 $f_n$ 相同，且 $\|g_n-f\|\le2\|f_n-f\|$。在 $I\setminus J_M$ 可将加项延为零，接口处单侧极限存在，因为 $v$ 为 $M$-Lipschitz，$f_n$ 和 $f$ 在空间变量上一致连续且时间截面规则。若还需 $\|g_n\|\le M$，可把输出径向截到以零为中心的闭球 $\|y\|\le M$。该映射是 $2$-Lipschitz，固定沿 $v$ 的值及 $f$ 的值。

**b)** 固定含 $t_0,t$ 的紧区间 $K\subset J_M$。所有解都留在某个闭球 $B\subset S$ 内，因为 $M\max_{s\in K}|s-t_0|<r$。有限维 Ascoli 定理及积分方程表明解族在 $K$ 上紧。任一在 $K$ 上的解都能延拓到 $J_M$：在任何属于 $J_M$ 的延拓端点，速度界给出的极限仍在 $S$，有限维局部存在定理适用。该存在定理也可直接由命题 3 的近似解、Ascoli 及引理 1 在积分方程中取极限得到。因此 $H(t)$ 是紧的，且可仅在 $K$ 上计算。

在 $K\times B$ 上，可把 $f$ 一致逼近为空间 Lipschitz、时间规则的向量场：用 $B$ 中有限细网的 Lipschitz 单位分解，以其加权组合各截面 $f(\cdot,x_j)$，引理 1 给出一致逼近。把分解定义到稍大的闭球，再截断输出使范数不超 $M$。任给两解，由 a) 的加项与输出截断分别构造近似场 $g_1,g_2$，使这两条解也是相应场的解。路径 $(1-\theta)g_1+\theta g_2$ 保持速度界和共同的空间 Lipschitz 界，其解由 Grönwall 连续依赖 $\theta$；两个端点属于同一连通的近似值集。

当逼近误差趋零，Ascoli 及引理 1 表明这类近似值集最终包含在 $H(t)$ 的任意开邻域内，否则选出反例值及其轨迹并取一致收敛子列即可矛盾。若 $H(t)$ 分裂成两个互不相交的非空紧集，取互不相交的开邻域，再从两边各取一点作上述构造，违背近似值集连通。故 $H(t)$ 连通。

---
