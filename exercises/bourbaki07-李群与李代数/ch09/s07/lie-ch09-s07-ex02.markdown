## 题面

**第 2 题**

设 $\mathrm{G} = \mathbf{SO}(2l + 1, \mathbf{R})$，其中 $l \geq 1$；我们使用 §4 习题 2 的记号。用 $\sigma$ 表示 $\mathrm{G}$ 在 $\mathbf{C}^{2l + 1}$ 上由恒等表示通过标量扩张得到的表示。

**a)** Z-模 X(T) 以 $\varpi_{1},\ldots,\varpi_{l-1},2\varpi_{l}$ 为基，同样也以 $\varepsilon_{1},\ldots,\varepsilon_{l}$ 为基。

**b)** 用 $\eta_{i}$ 表示元素 $e^{\varepsilon_{i}} + e^{-\varepsilon_{i}}$（属于 Z[X(T)]）。证明 $\mathbf{Z}[X(T)]^{W}$ 的每个元素都可写成 $\mathrm{P}(\eta_{1}, \ldots, \eta_{l})$，其中 P 是 l 个变量的、系数为整数的对称多项式。

**c)** 证明表示 $\Lambda^r\sigma (r\leq 2l + 1)$ 都是不可约的。对 $r\leq l$，证明等式

$$
\begin{array}{c} \operatorname{Ch} (\Lambda^ {r}   \sigma) = s _ {r} (\eta_ {1}, \ldots , \eta_ {l}) + (l - r + 2) s _ {r - 2} (\eta_ {1}, \ldots , \eta_ {l}) + \dots + \\ \qquad \qquad + \binom {l - r + 2 k} {k} s _ {r - 2 k} (\eta_ {1}, \ldots , \eta_ {l}) + \dots , \end{array}
$$

其中诸 $s_{k}$ 是 l 个变量的初等对称多项式。

$d$ ) 证明同态 $u:\mathbf{Z}[\mathrm{X}_1,\dots ,\mathrm{X}_l]\to \mathrm{R}(\mathrm{G})$（满足 $u(\mathrm{X}_i) = [\Lambda^i\sigma ]$）是一个同构。

## 解答

**a)** 标准环面是 $l$ 个相互独立的实旋转平面，所以 $X(T)=\bigoplus_i\mathbf Z\varepsilon_i$。$B_l$ 的 $\varpi_i=\varepsilon_1+\cdots+\varepsilon_i$ 对 $i<l$，且 $2\varpi_l=\varepsilon_1+\cdots+\varepsilon_l$，是另一组整基。

**b)** 每个变量的反演固定环为 $\mathbf Z[z_i+z_i^{-1}]$，因为 $z_i^m+z_i^{-m}$ 用二阶递推写成 $\eta_i$ 的整多项式。在各变量依次取反演不变量，再取置换不变量，得到所求。

**c)** 对 $r\le l$，外幂拥有最高权 $\varepsilon_1+\cdots+\varepsilon_r$，Weyl 维数为 $\binom{2l+1}r$。第 VIII 章 §13 习题 6 的望远镜乘积也适用 $r=l$，最后的最高权为 $2\varpi_l$。故相应单模即全外幂。其余外幂由行列式平凡和自对偶识别到低次数。

置
$$
F_r=\sum_{k=0}^{\lfloor r/2\rfloor}\binom{l-r+2k}{k}s_{r-2k}(\eta),
\quad F_{-1}=0.
$$
由 $\prod_i(1+\eta_i t+t^2)$ 的 $t^r$ 系数得到这个式子：先挑 $r-2k$ 个线性项，再从剩余位置挑 $k$ 个二次项。奇维标准模另有一个零权，故其生成函数还须乘 $(1+t)$，实际角色为 $F_r+F_{r-1}$。题给式只含前者，例如 $r=1$ 时少了常数 $1$。

**d)** 对 $r\le l$，$F_r+F_{r-1}$ 等于 $s_r$ 加上 $s_0,\ldots,s_{r-1}$ 的整线性组合，故这组角色与 $s_1,\dots,s_l$ 通过整三角换元互生成且代数独立。对照 b) 与角色同构即证。

---
