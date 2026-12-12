## 题面

**第 22 题**

第 4 节的约定除非另有说明均有效。

**(a)** 令$u, v$为有限维向量空间$\mathbf{E}$上的两个自同态，其中该空间定义在代数闭域$\mathbf{K}$上。对$\lambda$（$u$的特征值），令$\mathrm{E}_{\lambda}$为$\mathbf{E}$中被某个$u - \lambda \mathrm{I}$的幂所湮灭的向量组成的子空间。证明若$(\operatorname{ad} u)^n v = 0$，则$\mathrm{E}_{\lambda}$在$v$下稳定。

**(b)** 由 (a) 推出，若 g 是 E 上自同态组成的幂零李代数，则 E 是子空间$F_{j}$的直和（$1 \leqslant j \leqslant m$），这些子空间在 g 下稳定，并且在每个$F_{j}$上，每个$u \in g$的限制都可写成$\lambda_{j}(u)\mathbf{I} + u_{j}$，其中$\lambda_{j}(u) \in \mathbf{K}$，且$u_{j}$为幂零的。

**(c)** 若$\mathbf{K}$的特征为 2，$\mathrm{E} = \mathrm{K}^2$，且$\mathfrak{g}$为幂零代数$\mathfrak{sl}(2,\mathbf{K})$，证明$m = 1$，并且可能有$\lambda (u + v)\neq \lambda (u) + \lambda (v)$，其中$u,v$是$\mathfrak{g}$中的两个元素。（关于本题的后续内容，参见 § 5，习题 12。）

## 解答

**(a)** 对 $w\in E_\lambda$，令 $U=u-\lambda I$。从 $Uv=vU+[u,v]$ 归纳得到
$$
U^r v=\sum_{j=0}^r \binom rj ((\operatorname{ad}u)^jv)U^{r-j}.
$$
取 $r$ 足够大，每项或因 $j\ge n$ 为零，或作用于 $w$ 后因 $U^{r-j}w=0$ 为零。因此 $vw\in E_\lambda$。

**(b)** 对 $u,v\in\mathfrak g$，因 $\mathfrak g$ 幂零而有 $(\operatorname{ad}u)^n v=0$ 当 $n$ 充分大。故任一 $u$ 的所有广义特征空间都在 $\mathfrak g$ 下稳定。若某个稳定分量上仍有某 $u$ 具有多个特征值，便用其广义特征空间进一步拆分。每次真拆分使非零分量数增大，因而过程有限终止。终止时每个 $u|_{F_j}$ 只有一个特征值，减去该标量即幂零。

**(c)** 在特征二，每个迹为零的二阶矩阵特征多项式形如 $T^2+\det u$，只有一个特征值。并且 $E_{12},E_{21}$ 没有公共稳定直线：若有，则二者在该直线上幂零，必须同时消去它，而两核交零。因此 $m=1$。$u=E_{12},v=E_{21}$ 的唯一特征值都是 $0$，但 $u+v$ 的唯一特征值是 $1$。

---
