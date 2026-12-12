## 题面

设 $\mathbf{X}$ 是可度量化空间，设 $f$ 是 $\mathbf{X}$ 上的容度，满足 $f(\mathbf{A} \cup \mathbf{B}) \leqslant f(\mathbf{A}) + f(\mathbf{B})$。

a) 用习题 12 的记号，试证 $f^{*}(\mathbf{A} \cup \mathbf{B}) \leqslant f^{*}(\mathbf{A}) + f^{*}(\mathbf{B})$ 与 $f_{*}(\mathbf{A} \cup \mathbf{B}) \leqslant f_{*}(\mathbf{A}) + f^{*}(\mathbf{B})$，对任意两个子集 $\mathbf{A}, \mathbf{B}$（均属于 $\mathbf{X}$）成立[若 $\mathbf{K}$ 是包含于 $\mathbf{A} \cup \mathbf{B}$ 中的紧集，$\mathbf{U}$ 是包含 $\mathbf{B}$ 的开集，把 $\mathbf{K}$ 写成 $\mathbf{K} = (\mathbf{K} \cap \mathbf{U}) \cup (\mathbf{K} \cap \mathbf{C}\mathbf{U})$ 的形式。]

b) 设 K 是 X 的具有连续统的势的紧子集，(A, B) 是把 K 分成两个集的一个分划，使 A 或 B 的每个紧子集都是可数的[参见 § 5 习题 18 d)]。试证：若 $f(\{x\}) = 0$（对所有 $x \in \mathbf{X}$），且 $f(\mathbf{K}) > 0$，则 $\mathbf{A}$ 与 $\mathbf{B}$ 关于 $f$ 都不是可容的。

## 解答

**a)** 采用习题 12 对紧集值的内外扩张记号。若 $K$ 紧而 $U$ 开，$K\cap U$ 是包含于 $U$ 的紧集的递增并（用到闭余集的距离阈值，在 $U=X$ 时直接取 $K$）。由 $(\mathrm{CA}_{\mathrm{II}})$，$f(K\cap U)\le f_*(U)$。

若 $K\subset A\cup B$ 且开 $U\supset B$，则 $K\setminus U$ 紧且包含于 $A$。用次可加性于 $K=(K\setminus U)\cup(K\cap U)$，得 $f(K)\le f_*(A)+f_*(U)$。先对 $K$ 取上确界，再对 $U$ 取下确界，即得第二式。同理对开集 $V\supset A,U\supset B$，任一 $K\subset V\cup U$ 紧时 $K\setminus U\subset V$，故 $f_*(V\cup U)\le f_*(V)+f_*(U)$。再取开邻域的下确界得第一式。各式按扩展实数和有定义的情形理解。

**b)** 此处条件是 $A$ 或 $B$ 中的任一紧子集都可数，即两边分别都如此。由单点容量零、次可加性及 $(\mathrm{CA}_{\mathrm{II}})$，任一可数子集的容量为零。因此 $f_*(A)=f_*(B)=0$。将 a) 的第二式先后用于 $(A,B)$ 和 $(B,A)$，得
\[
f^*(A)\ge f(K)>0,\qquad f^*(B)\ge f(K)>0.
\]
于是两边都不容许，也就是关于外正则扩张 $f^*$ 都不可容。

若题末指关于题首原容量 $f$ 的可容性，缺少 $f=f^*$ 的条件，该字面结论有反例。在 $X=K=[0,1]$ 取 §5 习题 18 d) 的 Bernstein 分割，记两侧为 $A,B$，定义 $f(E)=\mu^*(E\cap A)$，其中 $\mu^*$ 是勒贝格外测度。它单调、次可加且对递增列连续（后一条由勒贝格外测度的容量性质）。对任一紧集 $L$，$f(L)=\mu(L)$：若 $L\cap A$ 的外测度小于 $\mu(L)$，取其可测包络后，$L$ 中的剩余有正测度且包含于 $B$，从而由勒贝格测度的内正则性含有正测度紧集，与 $B$ 的紧子集皆可数矛盾。因此 $f$ 在递减紧集上也连续，是容量，且满足 $f(K)=1$、单点为零。然而 $f(B)=0=f_*(B)$，$B$ 关于原 $f$ 可容。以上正不等式恰说明 $B$ 对外正则扩张不再可容。

---
