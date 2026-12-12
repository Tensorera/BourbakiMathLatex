## 题面

**第 19 题**

设 G 为李群，H 为 G 的紧子群。证明存在 H 的一个邻域 V，使得 G 中包含于 V 的每个子群都共轭于 H 的某个子群（将习题 18 a) 应用于 G 的紧子集空间，参见~《积分》，第八章，§5，第 6 节）。

## 解答

令 $\mathcal K(G)$ 为 $G$ 的非空紧子集的 Vietoris 空间，$G$ 以左平移作用。$G$ 有相容度量，此空间可用相应 Hausdorff 度量度量化，故完全正则。左平移作用连续且固有：在 $A,B$ 附近分别取形如 $\{C:C\subset U_A\}$、$\{C:C\subset U_B\}$ 的邻域，其中 $U_A,U_B$ 相对紧。若 $gC$ 从第一邻域移入第二邻域，则取 $c\in C$ 得 $g=(gc)c^{-1}\in U_BU_A^{-1}$，传输集相对紧。在分离空间上，逐点对具有相对紧传输邻域蕴含固有性，因为局部限制到紧的群参数后作用映射的闭性在底变换下成立。

$H$ 作为一个紧集，其左平移固定子就是 $H$。由第 18 题，存在 $\mathcal K(G)$ 中 $H$ 的邻域 $\mathcal U$，其中所有固定子均共轭于 $H$ 的子群。Vietoris 邻域由对紧集的包含条件和有限多个非空交条件给出，故可选包含 $H$ 的开集 $O\subset G$，使 $H\subset A\subset O$ 蕴含 $A\in\mathcal U$。由 $H$ 紧，选单位元相对紧邻域 $W$ 使 $\overline W H\subset O$，令 $V=WH$。若子群 $S\subset V$，则 $A=\overline S H$ 紧，且 $H\subset A\subset\overline W H\subset O$。由于 $S$ 左平移保持 $A$，它包含于 $A$ 的固定子，从而共轭于 $H$ 的某一子群。

---
