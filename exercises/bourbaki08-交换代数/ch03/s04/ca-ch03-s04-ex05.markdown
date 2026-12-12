## 题面

**第 5 题** ¶

设 A 为 Hensel 局部环，B 为有限生成 A-模的（不必交换的）A-代数，b 为 B 的双边理想，令 $\overline{\mathbf{B}} = \mathbf{B} / \mathfrak{b}$。

**(a)** 证明 $\varepsilon$ 中的每个幂等元 $\overline{\mathbf{B}}$ 都是 $\mathbf{B}$ 中某个幂等元的典范像（考虑由单个元素生成的 $\mathbf{B}$ 的子代数，将其化约到交换情形）。

**(b)** 令 $(\varepsilon_{n})_{n\geqslant 1}$ 为 $\overline{\mathbf{B}}$ 中元素的无限序列，使得

$$
\varepsilon_ {i} \varepsilon_ {j} = \delta_ {i j} \varepsilon_ {j}
$$

对于每个指标有序对 $(i,j)$。证明 B 中存在幂等元的正交序列 $(e_n)_{n\geq 1}$，使得 $\varepsilon_{n}$ 都是 $e_n$ 的典范像，对所有 $n$。（仿照代数，第 VIII 章，第 6 节，习题 10 作归纳；注意若 $e,e^{\prime}$ 是 B 的两个满足 $ee^{\prime} = 0$ 的幂等元，则 $e^{\prime} - e^{\prime}e = e''$ 是满足 $ee'' = e''e = 0$ 的幂等元。）

**(c)** 现在假设 b 是 B 的 Jacobson 根。令 n 为一个整数，$(\varepsilon_{ij})$（$1 \leqslant i \leqslant n, 1 \leqslant j \leqslant n$）为 $\overline{B}$ 中的元素族，满足 $\varepsilon_{ij}\varepsilon_{hk} = \delta_{jh}\varepsilon_{ik}$ 且 $1 = \sum_{i=1}^{n} \varepsilon_{ii}$。证明 B 中存在元素族 $(e_{ij})$（$1 \leqslant i \leqslant n, 1 \leqslant j \leqslant n$），满足 $e_{ij}e_{hk} = \delta_{jh}e_{ik}$ 且 $1 = \sum_{i=1}^{n} e_{ii}$，并且对于每个指标有序对，$\varepsilon_{ij}$ 是 $e_{ij}$ 的典范像。（使用 (b)、代数第 VIII 章第 6 节的习题 11 以及代数第 VIII 章第 1 节的习题 9。）推出若 $\overline{B}$ 同构于矩阵环 $\mathbf{M}_{r}(\overline{\mathbf{D}})$，其中 $\overline{D}$ 是不必交换的域，则 B 同构于矩阵环 $\mathbf{M}_{r}(\mathbf{D})$，其中 D 是有限生成 A-模的 A-代数，且其 Jacobson 根 $\mathfrak{d}$ 满足 $D/\mathfrak{d}$ 同构于 $\overline{D}$（参见代数，第 VIII 章，第 1 节，习题 9 和 3）。证明若进一步 B 是 A 上的 Azumaya 代数（第二章，第 5 节，习题 14），则 D 也是。~

## 解答

**(a)** 取幂等元的一个代表 $z\in B$。由有限 $A$-模上的行列式技巧，$z$ 整于 $A$，故交换代数 $A[z]$ 有限。其在 $\bar B$ 的像是 $A[z]/(\mathfrak b\cap A[z])$，包含所给幂等元。由第 3 题，$A[z]$ 为局部环有限直积，每个因子的商是局部环或零环。因而其商的任一幂等元可逐因子由 $0,1$ 提升，得到 $B$ 中所需幂等元。

**(b)** 若已提升 $e_1,\ldots,e_{n-1}$ 为两两正交的幂等元，令 $p=1-\sum_{i<n}e_i$。$\varepsilon_n$ 在 $\bar p\,\bar B\,\bar p$ 中，而 $pBp$ 的像正是这个角。角环是 $A$ 模直因子（投影 $b\mapsto pbp$），故有限，且以 $p$ 为单位作 $A$ 代数。对该角环应用 (a)，得到与前面各 $e_i$ 两侧正交的提升。归纳给出全序列。

**(c)** 用 (b) 提升各 $\varepsilon_{ii}$ 为 $p_i$。$1-\sum_i p_i$ 是根内幂等元，故为零。在 $p_iBp_1$ 和 $p_1Bp_i$ 中分别取 $u_i,v_i$ 提升 $\varepsilon_{i1},\varepsilon_{1i}$，并令 $u_1=v_1=p_1$。$v_i u_i$ 模根为 $p_1$，故在 $p_1Bp_1$ 可逆，因为可在 $B$ 中先给它加上 $1-p_1$ 得到可逆元，再限制到角。调整 $v_i$ 使 $v_i u_i=p_1$。于是 $u_i v_i$ 是模根等于 $p_i$ 的幂等元，且补幂等元 $p_i-u_i v_i$ 在根内，故为零。令 $e_{ij}=u_i v_j$，由正交性得到全套矩阵单位及所需各像。

若 $\bar B=M_r(\bar D)$，这些矩阵单位给出 $B=M_r(D)$，其中 $D=p_1Bp_1$，是有限 $A$ 模。矩阵环的 Jacobson 根为角环根的矩阵环，故 $D/\operatorname{Jac}(D)\simeq\bar D$。若 $B$ Azumaya，$D$ 作为其角直因子有限投射；还因 $B=M_r(D)$ 而忠实。对 $A$ 的每个剩余域，$M_r(D\otimes_A k)$ 是中央单代数，故 $D\otimes_A k$ 也是中央单代数（矩阵环继承角的中心与双边理想）。由 Azumaya 的有限投射及剩余域判别法，$D$ Azumaya。

---
