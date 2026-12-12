## 题面

设 A 是拓扑空间 X 的子集，用 D(A) 表示满足下列条件的所有 $x \in X$ 组成的集：对 x 的每个邻域 V，集合 $V \cap A$ 不是贫集。D(A) 包含于 $\overline{A}$。

a) 若 $\mathbf{B}$ 是 $\mathbf{X}$ 的子集且 $\mathbf{D}(\mathbf{B}) = \varnothing$，则

$$
\mathbf {D} (\mathbf {A} \cup \mathbf {B}) = \mathbf {D} (\mathbf {A})
$$

对 X 的每个子集 A 成立。

b) D(A) = ∅ 当且仅当 A 是贫集。[先证明：若 (U\_t) 是 X 的两两不相交的开子集族，且对每个 t，V\_t 是包含于 U\_t 中的（相对于 X 的）无处稠密集，则 ∪ V\_t 无处稠密。然后考虑 X 的开子集的一个极大集 M，其中每两个开集都不相交，且对每个 U ∈ M，A ∪ U 都是贫集；这样的极大集的存在性由佐恩引理建立。证明若 D(A) = ∅，则 A ∩ C W 无处稠密，其中 W 是 M 中诸集的并，进而证明 A 是贫集。]

c) 试证 $\mathbf{D}(\mathbf{A})$ 是闭集，且 $\mathbf{A} \cap \mathbf{CD}(\mathbf{A})$ 对所有 $A \subset X$ 是贫集[借助 b)，证明 $\mathbf{A} \cap \mathbf{CD}(\mathbf{A})$ 相对于开子空间 $\mathbf{CD}(\mathbf{A})$ 是贫集]。

$d$ ) 试证 $\mathbf{D}(\mathbf{A})$ 等于其内部的闭包。[若 $\mathbf{D}'(\mathbf{A})$ 是 $\mathbf{D}(\mathbf{A})$ 的内部的闭包，注意 $\mathbf{A} \cap \mathbb{C}\mathbf{D}'(\mathbf{A})$ 是以下两集之并：

$$
\mathbf {A} \cap \mathbb {C D} (\mathbf {A}) \quad \text { and } \quad \mathbf {A} \cap \mathbf {D} (\mathbf {A}) \cap \mathbb {C D} ^ {\prime} (\mathbf {A}). ]
$$

## 解答

**a)** 由单调性 $D(A)\subset D(A\cup B)$。若 $x\notin D(A)$ 且 $D(B)=\varnothing$，分别取使 $A$、$B$ 的交集为贫集的 $x$ 的邻域，并取交。其与 $A\cup B$ 的交为贫集，所以 $x\notin D(A\cup B)$。

**b)** 若 $A$ 贫，任何子集都贫，故 $D(A)=\varnothing$。反过来，先证提示中的性质：给定非空开集 $O$，若它与某 $U_t$ 相交，则 $O\cap U_t$ 内有非空开集避开 $\overline{V_t}$，并因位于 $U_t$ 而避开其余各 $V_s$。若它不遇到任何 $U_t$，则直接避开其并。故 $\bigcup_tV_t$ 无处稠密。

用佐恩引理取极大的两两不交非空开集族 $(U_t)$，其中每个 $A\cap U_t$ 贫（题面此处的 $A\cup U$ 应为 $A\cap U$）。其并 $W$ 稠密，否则在不遇到 $W$ 的某非空开集中，由 $D(A)=\varnothing$ 可取更小的非空开集，其与 $A$ 的交贫，违背极大性。写 $A\cap U_t=\bigcup_n V_{tn}$，各 $V_{tn}$ 在 $X$ 中无处稠密且包含于 $U_t$。上面性质表明 $A\cap W=\bigcup_n\bigcup_tV_{tn}$ 贫，而 $A\setminus W$ 位于无处稠密的 $X\setminus W$。故 $A$ 贫。

**c)** 若 $x\notin D(A)$，有开邻域 $U$ 使 $A\cap U$ 贫；整个 $U$ 都不遇到 $D(A)$。因此 $D(A)$ 闭。令 $O=X\setminus D(A)$。$O$ 中各点有相对开邻域，其与 $A$ 的交在 $O$ 中贫（由于 $O$ 开，无处稠密集限制到 $O$ 后仍无处稠密）。在 $O$ 内应用 b)，得 $A\cap O$ 相对贫，因而亦在 $X$ 中贫：任何相对无处稠密子集 $N\subset O$ 若在 $X$ 中的闭包含非空开集，该开集必遇到 $N$，与 $O$ 相交将给出相对闭包的非空内部。

**d)** 设 $D'=\overline{\operatorname{int}D(A)}$。由 c)，$A\setminus D(A)$ 贫；而 $D(A)\setminus D'$ 位于闭集 $D(A)$ 的边界，因而无处稠密。因此 $A\setminus D'$ 贫。在开集 $X\setminus D'$ 中每点于是都有与 $A$ 交为贫集的邻域，故不属于 $D(A)$。这说明 $D(A)\subset D'$，逆包含由 $D(A)$ 闭得到。

---
