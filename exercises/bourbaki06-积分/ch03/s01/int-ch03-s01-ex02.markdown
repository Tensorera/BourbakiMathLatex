## 题面

设 Y 是一个非紧且无穷远处可数的局部紧空间，并设 $(Y_{n})$ 是 Y 的紧子集的递增序列，构成 Y 的覆盖且 $Y_{n} \subset Y_{n+1}$ 对所有 n 成立，使得 Y 的每个紧子集都含于某个 $Y_{n}$ 之中（GT, I, §9, No. 9, 命题 15 的推论 1）。设 $\beta Y$ 是 Y 的 Stone--Čech 紧化（GT, IX, §1, 习题 7），则空间 $\mathcal{C}(\beta Y; \mathbf{R})$ 可等同于 Y 上有界连续实值函数所成的空间，且 Y 是 $\beta Y$ 中的稠密开集；对每个函数 $f \in \mathcal{C}(\beta Y; \mathbf{R})$ ，$\operatorname{Supp}(f)$ 就是 $\beta Y$ 中由满足下述条件的 $y \in Y$ 组成之集的闭包：$f(y) \neq 0$ 。回顾一下，若 $Z_{1}, Z_{2}$ 是 Y 的两个在 Y 中闭且不相交的子集，则闭包 $\overline{Z}_{1}, \overline{Z}_{2}$ 在 $\beta Y$ 中也不相交（GT, IX, §4, 习题 17）。

设 $\omega$ 是 $\beta\mathrm{Y}-\mathrm{Y}$ 的一个点，并令 $\mathrm{X}=\beta\mathrm{Y}-\{\omega\}$ 。试证：在空间 $\mathcal{K}(\mathrm{X};\mathbf{R})$ 上，No. 1 中定义的直接极限拓扑 $\mathcal{T}$ 与一致收敛拓扑相同。（若 $p$ 是对 $\mathcal{T}$ 连续的一个半范数，用反证法证明：存在数 $c > 0$ 使 $p(f) \leqslant c \| f \|$ 对每个函数 $f \in \mathcal{K}(\mathrm{X};\mathbf{R})$ 成立。否则，将存在函数的一个序列 $(f_n)$ （诸函数均属于 $\mathcal{K}(\mathrm{X};\mathbf{R})$ ） ，使 $\| f_n \| \leqslant 1$ ，$p(f_n) \geqslant n$ ，$\operatorname{Supp}(f_n) \cap Y_n = \emptyset$ ，且

$$
\operatorname{Supp} (f _ {n}) \cap \operatorname{Supp} (f _ {k}) = \varnothing
$$

对 $k < n$ 成立。然后设 $Z_{i}$ ( $i = 0,1$ ) 是诸集 $Y \cap \operatorname{Supp}(f_{2n + i})$ 的并；试证两集 $Z_{0}, Z_{1}$ 之一在 X 中相对紧（GT, X, §4, 习题 7），并由此导出矛盾。）

由此推出：空间 $\mathcal{K}(\mathbf{X};\mathbf{R})$ 赋以拓扑 $\mathcal{T}$ 后不是拟完备的。

## 解答

以零延拓将 $C_c(X)$ 嵌于 $C(\beta Y)$。一致拓扑较粗，只需证任何直极限连续半范数 $p$ 都受一致范数控制。若无此控制，递归构造 $f_n$ 如题。已选前各项后，令 $F=Y_n\cup\bigcup_{k<n}\operatorname{Supp}f_k$，为 $X$ 中紧集。取 $0\le\chi\le1$ 的紧支集函数，在 $F$ 的一个邻域上为 $1$。因 $\chi g$ 一律支撑在同一紧集，$p(\chi g)\le C\|g\|_\infty$。由反设可取 $\|g\|_\infty\le1$ 且 $p(g)>C+n$，令 $f_n=(1-\chi)g$，则范数至多 $1$、$p(f_n)>n$，且支集避开 $F$。

在 $Y$ 中，这些支集的迹局部有限：任一紧邻域包含在某个 $Y_N$，故只遇有限项。于是偶、奇两类迹的并 $Z_0,Z_1$ 分别闭且不交，其在 $\beta Y$ 中的闭包不交（题给 Stone–Čech 分离性质）。至少一类的闭包不含 $\omega$，因而是 $X$ 中紧集。该类所有 $f_n$ 的支集都含在其中，因为它们是 $Y$ 中非零点集在 $\beta Y$ 中的闭包。这与 $p$ 在同一紧支集阶段受一致范数控制矛盾，故两拓扑相同。

最后取 $Y$ 上一列非负紧支集函数 $\chi_n$，每个 $\chi_n\le1$，其正集覆盖 $Y$（可令 $\chi_n=1$ 于 $Y_n$）。视为 $X$ 上函数，$\sum_n 2^{-n}\chi_n$ 是有界 Cauchy 部分和的一致极限，在 $Y$ 上严格正，故在 $X$ 中的支集为整个 $X$。$X$ 非紧，否则它在 $\beta Y$ 闭、$\{\omega\}$ 开，与 $Y$ 稠密矛盾。故极限不在 $C_c(X)$，给出了不收敛的有界 Cauchy 序列，空间非拟完备。

---
