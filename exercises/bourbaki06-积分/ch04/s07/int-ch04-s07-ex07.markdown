## 题面

设 Y 是非空紧空间，R 是 $\mathcal{C}(\mathrm{Y};\mathbf{R})$ 的一个线性子空间，它包含常数、分离 Y 的点且是格序的（换言之，是一个 Riesz 空间）。

**a)** 设 $\mathcal{N}$ 是 $\mathcal{R}$ 的一个极大孤立子空间（第二章，§1 习题 4）；试证存在一个且仅一个点 $y_0$ ，使正线性形式 $\varphi : f \mapsto f(y_0)$

在 $\mathcal{R}$ 上是格的（第二章，§2 习题 5 b)），且 $\mathcal{N} = \overline{\varphi}(0)$ 。（为看出 Y 中至少存在一点，使满足 $f \geqslant 0$ 且属于 $\mathcal{N}$ 的所有函数在该点为零，用反证法，证明在相反的情形下，顾及 Y 的紧性以及 R 中序关系的定义，将有 N = R。为证明 Y 中使 N 中所有函数都为零的点所成之集 $Z(N)$ 化为单独一点，利用下述事实：N 是 R 中的一个超平面（第二章，§2 习题 5），以及 R 分离 Y 的点且包含常数。）

**b)** 在 $a$ ) 的假设下，试证 $y_0 \in \check{\mathrm{S}}_{\mathcal{R}}(\mathrm{Y})$ 。（令 $\mathrm{S} = \check{\mathrm{S}}_{\mathcal{R}}(\mathrm{Y})$ ，注意 $\mathcal{R}'$ （$\mathcal{C}(\mathrm{S}; \mathbf{R})$ 中由限制到 $\mathrm{S}$ 上的 $\mathcal{R}$ 中函数所构成的子空间）作为序向量空间典范地同构于 $\mathcal{R}$ （习题 6 c)），并且借助 $f \mapsto f|\mathrm{S}$ 的逆同构，正线性形式 $f \mapsto f(y_0)$ 给出 $\mathcal{R}'$ 上的一个格的正线性形式；然后把 $a$ ) 应用于 $\mathcal{R}'$ 。）

**c)** 对每个孤立子空间 $\mathcal{N}_0 \neq \mathcal{R}$ ，试证存在极大孤立子空间 $\mathcal{N} \supset \mathcal{N}_0$ 。（利用下述事实：若一个孤立子空间包含一个常数函数 $\neq 0$ ，则它等于 $\mathcal{R}$ 。）

**d)** 设 $\mathbf{Z}$ 是诸集 $\mathbf{Z}(\mathcal{N})$ （每个都化为一点）之并，其中 $\mathcal{N}$ 取遍 $\mathcal{R}$ 的极大孤立子空间所成之集；试证 $\mathbf{Z} = \check{\mathbf{S}}_{\mathcal{R}}(\mathbf{Y})$ 。（首先证明 $\mathbf{Z}$ 是闭的，注意若 $y \notin \mathbb{Z}$ ，则线性形式 $f \mapsto f(y)$ 在 $\mathcal{R}$ 上不是格的，从而（利用第二章，§2 习题 5 b)）线性形式 $f \mapsto f(y')$ 对一切点 $y'$ （充分接近 $y$ 者）也不是格的。然后利用第 3 号命题 7，证明每个函数 $f_0 \in \mathcal{R}$ 的下确界 $\alpha$ （在 $\mathbf{Y}$ 中取的）在 $\mathbf{Z}$ 的至少一个点上达到；为此，令 $\mathrm{M} = f_0^{-1}(\alpha)$ ，考虑子空间 $\mathcal{N}_0$ ，它由函数 $f \in \mathcal{R}$ （形如 $f_1 - f_2$ ）组成。

$\mathrm{M} = \overline{f}_0(\alpha)$ ，考虑子空间 $\mathcal{N}_0$ ，它由函数 $f \in \mathcal{R}$ （形如 $f_1 - f_2$ ，其中 $f_1 \geqslant 0$ ，$f_2 \geqslant 0$ ，且 $f_1$ 与 $f_2$ 在 $\mathrm{M}$ 上为零）组成；证明 $\mathcal{N}_0$ 是孤立的，并利用 $c$ 。）

## 解答

**a)** 将孤立子空间理解为 Riesz 空间中的序理想。它由其中的正元素线性张成，因为取正负部仍在理想中。若 $\mathcal N$ 的正元素没有公共零点，紧性给出有限个这样的元素，其和在全 $Y$ 严格为正，因而在某个常数 $\varepsilon>0$ 之上。由理想性质 $\mathcal N$ 就包含 $1$，继而包含所有函数，矛盾。故存在公共零点 $y_0$。

商 $\mathcal R/\mathcal N$ 为 Riesz 空间，且因 $\mathcal N$ 极大，商中每个非零正元素都生成整个序理想，故都是序单位。记 $e=1+\mathcal N$；它非零。商中任意元素的正部与负部不能同时非零，否则其中任一个作为序单位可控制另一个，违背二者不交。故商全序。既然每个正元素都控制一个严格正的 $e$ 的倍数，对于任意 $z$，令 $c=\sup\{s:se\le z\}$，就有 $z=ce$：否则 $z-ce$ 或其负严格为正并控制某 $\varepsilon e$，与上确界矛盾。此上确界有限，因为 $e$ 是序单位。因此商是带通常序的 $\mathbf R$；其规范商映射是格同态。由于 $y_0$ 处的点值在 $\mathcal N$ 上为零且在 $1$ 上为一，正是此映射，故其核为 $\mathcal N$。若还有另一个公共零点，其点值给出同一个商映射，与分点矛盾。

**b)** 令 $S=\check S_{\mathcal R}(Y)$。由习题 6(c)，限制到 $S$ 是保序且反映次序的同构到 $\mathcal R|S$，所以保持其内在格运算。点值 $f(y_0)$ 由此给出 $\mathcal R|S$ 上在 $1$ 取一的格同态，其核是极大序理想（商为 $\mathbf R$）。应用 a)，它等于 $S$ 中某个 $s$ 的点值。$\mathcal R$ 分点，所以 $s=y_0$。

**c)** 真理想均不含 $1$，而真理想链的并仍是理想、且仍不含 $1$。由 Zorn 引理可在给定真理想以上取极大者。

**d)** 由 a)，$Z$ 包含于那些使点评价为格同态的点；反向也成立，因为在 $1$ 取一的格同态满射到 $\mathbf R$，核为极大序理想。故 $Z$ 是全部等式
$$
(f\vee_{\mathcal R}g)(y)=\max(f(y),g(y))
$$
的公共成立集，是闭集，且由 b) 有 $Z\subset S$。取任意 $f_0\in\mathcal R$，令 $\alpha=\min_Y f_0$、$M=\{f_0=\alpha\}$。令 $\mathcal N_0$ 由在 $M$ 上为零的非负函数之差组成。它是线性空间，且若 $f=f_1-f_2$ 属于它，$|g|_{\mathcal R}\le|f|_{\mathcal R}$，则 $g$ 的两个格正负部都受 $f_1+f_2$ 控制，故也在 $M$ 上为零，于是 $g\in\mathcal N_0$。此理想不含 $1$，且含 $f_0-\alpha$。由 c) 将它扩大到极大理想，再由 a) 得到其中所有函数的公共零点 $y\in Z$，故 $f_0(y)=\alpha$。因此 $Z$ 与每个 $\mathcal R$ 中函数的最小点集相交，由习题 3(e) 得 $S\subset Z$。合起来即 $Z=S$。

---
