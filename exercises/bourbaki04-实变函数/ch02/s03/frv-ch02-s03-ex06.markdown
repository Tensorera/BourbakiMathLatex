## 题面

¶ 设 $\mathrm{I} = [a, b]$ ，$\mathrm{A} = [c, d]$ 是 $\mathbf{R}$ 上的两个紧区间；设 $\mathbf{f}$ 是定义在 $\mathrm{I} \times \mathrm{A}$ 上、取值于完备赋范空间 $\mathrm{E}$ （$\mathbf{R}$ 上的）中的函数，使得：对一切 $\alpha \in \mathrm{A}$ ，映射 $t \mapsto \mathbf{f}(t, \alpha)$ 在 $\mathrm{I}$ 上是规则的；$\mathbf{f}$ 在 $\mathrm{I} \times \mathrm{A}$ 上有界；并且集 $\mathrm{D}$ ——即 $\mathbf{f}$ 在 $\mathrm{I} \times \mathrm{A}$ 中的不连续点所成的集——与每条直线 $x = x_0$ 以及每条直线 $\alpha = \alpha_0$ 都只交于有限多个点（ $x_0 \in \mathrm{I}$ ，$\alpha_0 \in \mathrm{A}$ ）。

a) 试证函数 $\mathbf{g}(\alpha) = \int_{a}^{b} \mathbf{f}(t, \alpha) dt$ 在 A 上连续（给定 $\alpha_0 \in \mathrm{A}$ 与 $\varepsilon > 0$ ，证明存在 $\alpha_0$ 的一个邻域 V 以及含于 I 中的有限多个区间 $J_k$ ，其长度之和 $\leqslant \varepsilon$ ，使得若用 J 表示 $\bigcup_{k} J_k$ 在 I 中的余集，则 $\mathbf{f}$ 在 $\mathrm{J} \times \mathrm{V}$ 上连续）。

b) 试证积分次序交换公式（II, p.~77，公式 (15)）仍然成立（用与 a) 中相同的方法）。

## 解答

a) 固定 \(\alpha_0\)，把 \(f\) 在水平截面上的有限个联合不连续点，用总长小于 \(\eta\) 的有限个相对开区间 \(J_k\) 覆盖。余集 \(K\) 紧，\(f\) 在每个 \((t,\alpha_0)\)（\(t\in K\)）处联合连续。由紧性，这推出
\[
\sup_{t\in K}\|f(t,\alpha)-f(t,\alpha_0)\|\longrightarrow0.
\]
例如若不成立，可取反例 \(t_n\in K,\alpha_n\to\alpha_0\)，再使 \(t_n\) 子列趋于 \(t_*\in K\)，与 \((t_*,\alpha_0)\) 处的连续性矛盾。删去区间上的误差至多 \(2\|f\|_\infty\eta\)，故 \(g\) 连续。

括号内若要求 \(f\) 在 \(K\times V\) 每个点都连续，这并不由条件推出。可在矩形内取一个稠密序列 \((x_n,\alpha_n)\)，使横坐标彼此不同、纵坐标也彼此不同，在该序列上令 \(f(x_n,\alpha_n)=1/n\)，其余取零。它恰在这些点不连续，且各水平截面为阶梯函数；只要 \(K\) 含一个区间，就无这样的 \(V\)。上述估计只需在 \(K\times\{\alpha_0\}\) 联合连续。

b) 每个竖截面也至多有有限个不连续点，故有 Riemann 积分（亦可在分点两侧取有界反常积分）；交换变量重复 a) 证明其积分作为 \(t\) 的函数连续。为验证交换公式，注意联合不连续点集 \(D\) 是各闭的振荡集 \(\{\operatorname{osc}f\ge1/n\}\) 的并，因而 Borel。其各竖截面有限，由标量 Tonelli 定理知 \(D\) 的平面测度为零。在 \(D\) 外 \(f\) 连续，值域可分（可分度量空间的子空间仍可分），所以把 \(f\) 在 \(D\) 上置零后得到有界的 Bochner 可测函数。切片积分对各参数均不变，因为每切片仅删去有限点。对修改后的函数应用 Bochner 的 Fubini 定理，即给出原来的两个迭代积分相等。

---
