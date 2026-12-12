## 题面

**第 20 题**

沿用第 2 项的记号，并假设 k 可交换。考虑以下情形：

$(B_{l})\ n=2l+1\ (with\ l\geqslant1),\ k\ is\ of\ characteristic\neq2\ and\ k^{n}\ is\ equipped$ 配备二次型 $Q=x_{1}x_{n}+\cdots+x_{l}x_{l+2}+x_{l+1}^{2};$

$(C_{l}) \ n = 2l \ (\text{其中 } l \geqslant 1) \ \text{且} \ k^{n} \ \text{配备交错型 } \Phi \ \text{使得 } \Phi(e_{i}, e_{j}) = 0 \ \text{对} \ 1 \leqslant i \leqslant n, \ 1 \leqslant j \leqslant n \ \text{且} \ i \leqslant j, \ \text{除非} \ i \leqslant l, \ j = n + 1 - i, \ \text{此时} \Phi(e_{i}, e_{j}) = 1;$

$(D_{l})\ n = 2l \text{ (其中 } l \geqslant 2), k \text{ 的特征 } \neq 2 \text{ 且 } k^{n} \text{ 配备二次型 } Q = x_{1}x_{n} + \cdots + x_{l}x_{l+1}.$

以 $G_{1}$ 表示特殊正交群 $\mathbf{SO}(Q)$（情形 $(B_{l})$ 和 $(D_{l})$），并表示辛群 $\mathbf{Sp}(\varPhi)$（情形 $(C_{l})$）。置

$$
\mathrm{B} _ {1} = \mathrm{G} _ {1} \cap \mathrm{B}, \quad \mathrm{N} _ {1} = \mathrm{G} _ {1} \cap \mathrm{N} \text {and} \mathrm{T} _ {1} = \mathrm{G} _ {1} \cap \mathrm{T} = \mathrm{B} _ {1} \cap \mathrm{N} _ {1}.
$$

**a)** 证明 $N_{1}$ 在直线 $ke_{i}$ 集合上的作用定义了一个同态：其定义域为 $N_{1}$，核为 $T_{1}$，且满射到 $W_{1}$（它是 $S_{n}$ 的子群），从而可将 $W_{1}$ 认作 $N_{1}/T_{1}$。证明 $W_{1}$ 是由下列元素生成的 $S_{n}$ 的子群：

$\sigma_{j} = s_{j}s_{n - j}$（$1\leqslant j <   l$）以及 $\sigma_l = s_{l - 1}s_ls_{l - 1}$，情形 $(\mathrm{B}_l)$；

$\sigma_{j} = s_{j}s_{n - j}$（$1\leqslant j <   l$）以及 $\sigma_l = s_l$，情形 $(C_l)$；

$$
\text { the } \sigma_ {j} = s _ {j} s _ {n - j} \text { for } 1 \leqslant j <   l \text { and by } \sigma_ {l} = s _ {l - 1} s _ {l} s _ {l - 1} s _ {l} s _ {l + 1} s _ {l} \text { in case } (D _ {l}).
$$

**b)** 令 $S_{1}$ 为由 $\sigma_{j}$（其中 $1 \leqslant j \leqslant l$）组成的集合。证明 $(\mathrm{G}_{1}, \mathrm{B}_{1}, \mathrm{N}_{1}, \mathrm{S}_{1})$ 是一个 Tits 系统（要证明 $G_{1}$ 的由 $B_{1}$ 和 $N_{1}$ 生成的子群 H 等于整个 $G_{1}$，按《代数》第 II 章 §10 第 13 项论证），注意到 H 包含 $G_{1}$ 的下三角子群，并且对于任意 $\xi_{i} \in k$（$2 \leqslant i \leqslant n$），存在矩阵 $b = (b_{ij}) \in B_{1}$，满足 $b_{11} = 1$、$b_{1i} = \xi_{i}$（$2 \leqslant i \leqslant n - 1$），且 $b_{1n} = \xi_{n}$（情形 $(\mathrm{C}_{l})$），而 $b_{1n} = 0$（情形 $(\mathrm{B}_{l})$ 和 $(\mathrm{D}_{l})$）。然后仿照第 2 项，引入子群 $G_{1,j} = G_{1} \cap (G_{j}, G_{n-j})$（$1 \leqslant j < l$）以及子群 $G_{1,l}$，其元素固定 $G_{1}$

$e_i$（$i \neq l, l + 1, l + 2$）以及由 $e_l, e_{l+1}$ 和 $e_{l+2}$ 生成的子空间，情形 $(B_l)$；

$e_{i}$（$i \neq l, l + 1$）以及由 $e_{l}$ 和 $e_{l+1}$ 生成的平面，情形 $(\mathrm{C}_{l})$；$e_{i}$（对于 i < l - 1 或 $i > l + 2$）以及由 $e_{l-1}$ 和 $e_{l+1}$、$e_{l}$ 和 $e_{l+2}$ 生成的两个平面，情形 $(\mathrm{D}_{l})$。

证明 $G_{1,j}$ 分别可以认作 $\mathbf{GL}(2,k)$、$\mathbf{SL}(2,k)$ 或习题 19 中的特殊正交群。

$^{*}c)$ 证明群 $W_{1}$ 的 Coxeter 图在上述三种情形中分别为 $(B_{l})$、$(C_{l})$ 或 $(D_{l})$ 型（第 VI 章，§4，第 1 项）。

$d$）证明：对 $\mathbf{S}_1$ 的任意子集 X，子群 $\mathbf{G}_{1\mathbf{X}}$ 由满足 $g\in \mathbf{G}_1$ 且 $g(\mathrm{V}_i) = \mathrm{V}_i$ 对所有 $i$（其中 $\sigma_{i}\notin \mathbf{X}$）的元素组成；但在情形 $(\mathrm{D}_l)$ 中，若 $\mathrm{V}_{r - 1}$ 表示由 $e_1,\dots ,e_{r - 1}$ 和 $e_{r + 1}$ 生成的子空间，则同一断言成立。仿照习题 18 b)，推出存在一个双射 $j$，从与 $(\mathrm{G}_1,B_1)$ 相关的建筑到满足 $\neq 0$ 的全各向同性子空间集合（情形 $(\mathrm{B}_l)$ 和 $(\mathrm{C}_l)$），以及维数满足 $\neq 0$ 且 $\neq r - 1$ 的全各向同性子空间集合（情形 $(\mathrm{D}_l)$）。证明 I 的点 $a_1,\ldots ,a_k$ 属于同一个面，当且仅当 $\{j(a_1),\dots ,j(a_k)\}$ 是一个旗。

## 解答

把成对的双曲基向量记为 $e_i,e_{\bar i}$，$\bar i=n+1-i$；在 $B_l$ 另有中间向量。

**a)** 单项式矩阵保给定形式，必置换这些双曲对，可在对内换位；奇正交的中间直线必保持。相反，任意对置换可由成对基变换实现，辛情形对内换位时改一个符号以保持交错型，奇正交情形可用中间向量取负补偿行列式。在偶特殊正交中对内换位总数必须偶；对角缩放与置换各整对的行列式均为一，而每个对内换位行列式为负，故这也是充要条件。作用的核恰为对角群 $T_1$。令 $s_i=(i,i+1)$。对置换由 $\sigma_j=s_js_{n-j}$（$j<l$）生成。在 $B_l$，最后生成元应为 $(l,l+2)=s_ls_{l+1}s_l$，题面原式会移动必须保持的中间指标。在 $C_l$，最后生成元为 $s_l$。在 $D_l$，最后生成元为 $(l-1,l+1)(l,l+2)$，正是题面给出的字；它与 $\sigma_{l-1}$ 的积换位两个末双曲对，各对的偶换位再由共轭获得。因此三类生成断言成立，经 $B_l$ 的这一更正。

**b)** 可用分裂连通约化群的 Bruhat 分解与秩一乘法定理。取对角分裂环面 $\operatorname{diag}(t_1,\ldots,t_l,[1],t_l^{-1},\ldots,t_1^{-1})$，其标准权线就是各坐标线（奇维情形加中间零权线），故代数环面的正规化子在 $k$ 点上正是 $N_1$，不能用有限域中仅由环面 $k$ 点定义的正规化子代替。适配双曲完全旗的上三角群是分裂 Borel，且在偶正交中同时稳定两个标准极大各向同性补全。它的 $k$ 点即 $B_1$。对所列标准简单根，简单秩一元正是 a) 的 $\sigma_j$；可由双曲对权 $\epsilon_i$ 的根 $\epsilon_i-\epsilon_{i+1}$，以及末根 $\epsilon_l$、$2\epsilon_l$、$\epsilon_{l-1}+\epsilon_l$ 直接读出。由分裂 Bruhat 定理有 $G_1=B_1N_1B_1$，并有简单双陪集乘法公式。各秩一根群的非平凡元被相应反射代表变为负根元，给 (T4)。所以是 Tits 系统。可参见分裂情形的 [Tits systems](https://math.stanford.edu/~conrad/249BW16Page/handouts/titssystem.pdf)。

题示局部子群的识别可直接核对：$j<l$ 时，在 $\langle e_j,e_{j+1}\rangle$ 任取 $\operatorname{GL}_2(k)$，在对偶坐标平面施逆转置，其他向量固定。末根的活动部分在 $B_l$ 是三维特殊正交群（同上题），在 $C_l$ 是二维辛群 $\operatorname{SL}_2(k)$，在 $D_l$ 是两指定对偶全各向同性平面上的 $\operatorname{GL}_2(k)$ 与其逆转置。正交情形的首行提示中 $b_{1n}=0$ 不能同时对任意其他首行值成立，例如 $B_1$ 中保持对偶二次型会把该项与中间项平方联系起来。

**c)** 用上述作为有符号置换的生成元。相接的普通相邻对置换之积阶三，互不相接者阶二。$B_l,C_l$ 的末端单对换位与前一相邻对置换之积阶四，其余交换，分别给 $B_l,C_l$ 的同一 Coxeter 图。$D_l$ 的最后两个生成元交换，二者各与 $\sigma_{l-2}$ 乘积阶三，且和其余早期生成元交换，得到叉形 $D_l$ 图（$D_2=A_1\times A_1$，$D_3=A_3$）。

**d)** 对 $B_l,C_l$，取标准全各向同性子空间 $V_i$（$1\le i\le l$）。其稳定子的 Bruhat 标签恰由保持该子空间的 $\sigma_j$ 生成：$B_1$ 已固定它，稳定子是包含 $B_1$ 的标准抛物子群，而直接看基向量，唯一不固定 $V_i$ 的简单反射为 $\sigma_i$。故 $G_{1X}$ 是对所有缺指标的这些稳定子的交。由双曲基延拓（奇维时可以在正交补中改中间向量符号以调整行列式），各维数的全各向同性子空间构成相应轨道，且任何全各向同性旗可补成标准型完整旗的像。这证明所求等变双射和面的旗判别。

在 $D_l$ 须把末两顶点取为 $U=\langle e_1,\ldots,e_l\rangle$ 及 $U'=\langle e_1,\ldots,e_{l-1},e_{l+1}\rangle$，分别对应 $\sigma_l,\sigma_{l-1}$，其余仍为 $V_i$（$i\le l-2$）。每个也恰被其他简单反射保持，故同样的交公式适用。极大全各向同性空间分成两个 $\operatorname{SO}$ 轨道，由 $l-\dim(U\cap U')$ 的奇偶型区分：适配双曲基可把给定对化为末若干双曲对对内换位，行列式符号就是这个奇偶；保持一个极大空间的正交变换因对角块为 $A,(A^{-1})^{\mathsf T}$ 而行列式为一。于是顶点是维数 $1,\ldots,l-2$ 的全各向同性空间以及两族极大空间。成面的条件是低维空间构成链，均包含于所选极大空间，至多取每族一个；若两族各取一个，二者交维数须为 $l-1$。这些条件从标准室直接读出，反向可选适配双曲基补全为同型完整标志，极大空间的族保证可用行列式一的变换。原文最后若要求这些空间全按包含排序，则在 $D_l$ 不成立，因为同室的 $U,U'$ 互不相含。

---
