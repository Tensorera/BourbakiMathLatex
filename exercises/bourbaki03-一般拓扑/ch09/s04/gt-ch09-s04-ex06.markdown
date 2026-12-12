## 题面

证明：在正规空间 X 中，X 的每个是闭集的可数并的子空间 Y 都是正规的。[设 A、B 是 Y 的两个不相交的闭子集，并设 Y 是闭子集组成的一个递增序列 $(\mathbf{Y}_n)$ （在 $\mathbf{X}$ 中）的并。用归纳法定义开子集的两个序列 $(\mathbf{U}_n), (\mathbf{V}_n)$ （$\mathbf{X}$ 的），使得：(i) $\overline{\mathbf{U}_n \cap \mathbf{Y}_n}$ 与 $\overline{\mathbf{V}_n \cap \mathbf{Y}_n}$ 不相交；(ii) $\mathbf{U}_n \cap \mathbf{Y}_n$ 包含 $\mathbf{A} \cap \mathbf{Y}_n$ 以及诸集 $\overline{\mathbf{U}_i \cap \mathbf{Y}_i}$ （对 $1 \leqslant i \leqslant n$ ）；且 $\mathbf{V}_n \cap \mathbf{Y}_n$ 包含 $\mathbf{B} \cap \mathbf{Y}_n$ 以及诸 $\overline{\mathbf{V}_i \cap \mathbf{Y}_i}, 1 \leqslant i \leqslant n$ 。]

## 解答

写 $Y=\bigcup_nY_n$，各 $Y_n$ 在 $X$ 中闭。取 $Y$ 中不交闭集 $A,B$，则 $A\cap Y_n$ 在 $X$ 中闭且不交于 $\overline B^{\,X}$。由正规性取开集 $U_n$ 包含 $A\cap Y_n$ 且 $\overline U_n\cap B=\varnothing$。同样取开集 $V_n$ 包含 $B\cap Y_n$ 且 $\overline V_n\cap A=\varnothing$。于是
\[
U=\bigcup_n\left(U_n\setminus\bigcup_{k\le n}\bar V_k\right),\qquad
V=\bigcup_n\left(V_n\setminus\bigcup_{k\le n}\bar U_k\right)
\]
分别是 $A,B$ 的开邻域。若一点同属 $U,V$，取相应指标 $n,m$；若 $m\le n$，第一项已排除 $V_m$，若 $n\le m$，第二项已排除 $U_n$。故 $U,V$ 不交，与 $Y$ 相交就得到 $Y$ 中的分离。Hausdorff 性由子空间继承，故 $Y$ 正规。

---
