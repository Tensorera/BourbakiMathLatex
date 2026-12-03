## 题面

(a) 设 $X$ 是环 $\mathbf{A}$ 上的一个方阵，它可以写成一个上三角矩阵 $(X_{ij})$ （由矩阵组成 $(1 \leqslant i \leqslant p, 1 \leqslant j \leqslant p)$ ）。证明：若每个方阵 $X_{ii}$ $(1 \leqslant i \leqslant p)$ 都可逆，则 $X$ 也可逆，且 $X^{-1}$ 可写成一个上三角矩阵 $(Y_{ij})$ $(1 \leqslant i \leqslant p, 1 \leqslant j \leqslant p)$ ，对应于指标集的同一分划。当 $\mathbf{A}$ 是域时，证明这一使 $X$ 可逆的充分条件也是必要的。

(b) 给出一个环 A 和一个矩阵 $\begin{pmatrix} a & 1 \\ 0 & b \end{pmatrix}$ （其中 $a \in \mathbf{A}, b \in \mathbf{A}$ ），该矩阵可逆，但 $a$ 或 $b$ 在 A 中均不可逆，且其逆矩阵 $\begin{pmatrix} a' & b' \\ c' & d' \end{pmatrix}$ 满足 $b' \neq 0$ 和 $c' \neq 0$ （取 A 为无限维向量空间的自同态环）。

## 解答

**(a)** 记 $D=\operatorname{diag}(X_{11},\ldots,X_{pp})$。各块可逆时，$X=D(I+N)$，$N$ 为严格块上三角矩阵，因而 $N^p=0$。$I+N$ 的逆是 $\sum_{j=0}^{p-1}(-N)^j$，所以 $X^{-1}$ 仍按原分块上三角。

若 $A$ 是除环，矩阵 $X$ 保持由前 $k$ 个列块对应坐标组成的有限维子空间。若 $X$ 可逆，则它在每个这样的子空间上都是单射，故满射。两相邻子空间的商上诱导的映射于是可逆，其矩阵就是相应的 $X_{kk}$。

**(b)** 设 $A$ 为有基 $(e_0,e_1,\ldots)$ 的向量空间的自同态环，令 $S(e_i)=e_{i+1}$，$T(e_{i+1})=e_i$、$T(e_0)=0$。令 $P$ 为投到 $ke_0$ 的坐标投影。则 $TS=1$、$ST=1-P$、$PS=TP=0$。由此直接验证

$$
\begin{pmatrix}S&1\\0&T\end{pmatrix}^{-1}
=\begin{pmatrix}T&-1\\P&S\end{pmatrix}.
$$

$S$ 非满射、$T$ 非单射，所以均不可逆。逆矩阵的两个非对角块 $-1,P$ 都非零。

---
