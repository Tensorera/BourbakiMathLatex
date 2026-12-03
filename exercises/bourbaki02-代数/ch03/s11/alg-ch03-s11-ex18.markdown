## 题面

设 $z = \sum_{H} \alpha_{H} e_{H}$ 为 n 维向量空间 E 的一个非零纯 p-向量，用它关于 E 的任意基 $(e_{i})_{1 \leqslant i \leqslant n}$ 的分量表示。设 G 为 $[1, n]$ 的具有 p 个元素的子集，使得 $\alpha_{G} \neq 0$ ；令 $(i_{h})_{1 \leqslant h \leqslant p}$ 为 G 中指标按递增顺序排列的序列，而 $(j_{k})_{1 \leqslant k \leqslant n - p}$ 为 G 的补集 $G'$ 中指标按递增顺序排列的序列。对每对有序指标 $(h, k)$ （满足 $1 \leqslant h \leqslant p$ , $1 \leqslant k \leqslant n - p$ ），令 $\beta_{hk}$ 为 z 的分量 $\alpha_{H}$ （对应于 $[1, n]$ 的子集 H），该子集 H 由 G 中异于 $i_{h}$ 的 p - 1 个指标以及指标 $j_{k} \in G'$ 组成；设 X 为具有 p 行和 n - p 列的矩阵 $(\beta_{hk})$ 。给定 $[1, n]$ 的任意 p 元子集 L，使得 $L \cap G$ 具有 $q \geqslant 1$ 个元素，证明 $(\alpha_{G})^{q-1} \alpha_{L}$ 除符号外等于 X 的 q 阶子式，该子式由满足 $i_{h} \in G \cap G$ 的指标 h 的行和满足 $j_{k} \in L \cap G$ 的指标 k 的列组成。（把 z 写成 $\alpha_{G} y_{1} \wedge y_{2} \wedge \cdots \wedge y_{p}$ 的形式，其中向量 $y_{i}$ 使得：在以 $y_{i}$ 为列的 n 行 p 列矩阵 Y 中，由指标属于 G 的行组成的子矩阵是单位矩阵。）

## 解答

原书印刷第 651 页中的指标是 $q=|L\setminus G|$，行取 $i_h\in G\setminus L$，列取 $j_k\in L\setminus G$。当前题面漏了补集。如果按 $q=|L\cap G|$ 及 $j_k\in L\cap G$ 的字面写法，则没有这样的列（每个 $j_k$ 都在 $G'$ 中），所述子式无法定义。以下用原书的指标证明。

设 $V$ 是 $z$ 的关联 $p$ 维子空间。投影到由 $G$ 中基元生成的空间，其在 $V$ 上的行列式系数由 $\alpha_G\ne0$ 保证非零，所以是同构。取 $e_{i_h}$ 在 $V$ 中的唯一原像 $y_h$，则
$$
y_h=e_{i_h}+\sum_k c_{hk}e_{j_k},\qquad
z=\alpha_G\,y_1\wedge\cdots\wedge y_p.
$$
第二式由比较 $e_G$ 的系数得出，因为两个非零向量都在一维空间 $\bigwedge^p V$ 中。

把此式展开，恰以 $j_k$ 替掉 $i_h$ 的坐标为 $\beta_{hk}=\pm\alpha_G c_{hk}$。这里还须追踪被换元素移到有序指标位置所得的符号。确切地说，先把 $e_{j_k}$ 从第 $h$ 位移至末尾给 $(-1)^{p-h}$，然后把它从末尾移至递增的位置给 $(-1)^{|\{i\in G\setminus\{i_h\}:i>j_k\}|}$。为了在计算子式时得到统一的行列符号，改用逐列插入后统一重排：等价地，令 $G$ 的元素在全部指标顺序中排在 $G'$ 前面（两组内部顺序照旧）。此时每个 $\beta_{hk}$ 在新顺序下的坐标为 $(-1)^{p-h}\alpha_G c_{hk}$。

若继续用原来按 $1,\ldots,n$ 排序的坐标，则其相对新顺序还要乘 $(-1)^{|\{i\in G:i>j_k\}|-\mathbf 1_{i_h>j_k}}$。这个额外的 $\mathbf 1_{i_h>j_k}$ 因子并不总能由分别的行、列符号表示。因此，对题目定义的无号分量矩阵 $X=(\beta_{hk})$，原书所称“除符号外”还须理解为先按每个单次替换的符号对条目归一化，然后整个子式另有一个由排序产生的全局符号。

具体地，设 $R=\{h:i_h\notin L\}$、$T=\{k:j_k\in L\}$，则两者大小都为 $q$。$e_L$ 的系数由恰好在这些 $h$ 位取 $G'$ 中的项而得到，其展开式是
$$
\alpha_L=\varepsilon_L\alpha_G\det(c_{hk})_{h\in R,\ k\in T},
$$
其中 $\varepsilon_L$ 是把未替换的 $G$ 项与选中的 $G'$ 项重排为 $L$ 的递增序列所得的符号（相对于固定的行列顺序）。所以令 $\widetilde\beta_{hk}$ 表示将 $\beta_{hk}$ 按该单次替换符号归一化为 $\alpha_G c_{hk}$ 后的条目，即有
$$
\alpha_G^{q-1}\alpha_L
=\varepsilon_L\det(\widetilde\beta_{hk})_{h\in R,\ k\in T}.
$$
若 $G$ 在基顺序的开头，原次序中的单次替换符号只依赖于 $h$，于是无号分量矩阵 $X$ 的断言确实成立。对一般次序则可能失败：取 $G=\{1,3\}$、$G'=\{2,4\}$，且 $y_1=e_1+e_2+e_4,\ y_2=e_3+e_2+e_4$，令 $z=y_1\wedge y_2$。在特征不为 $2$ 的域上，$\alpha_G=1,\alpha_{\{2,4\}}=0$，而题设按递增坐标得到 $X=\begin{pmatrix}1&-1\\1&1\end{pmatrix}$，行列式为 $2$，不能仅靠一个全局符号修正。

---
