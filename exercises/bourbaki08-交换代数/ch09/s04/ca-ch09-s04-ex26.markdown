## 题面

**第 26 题**

设 A 是一个诺特整环，X 是拓扑空间 $\operatorname{Spec}(A)$，Nor(X) 是习题 25 中引入的 X 的子空间，$\overline{A}$ 是 A 的整闭包。我们假设存在 A 的一个非零元素 $f$，使得环 $A[f^{-1}]$ 是整闭的，并且对于 A 的每个极大理想 m，环 $\overline{A}_{m}$ 是有限 A $_{m}$-代数。把 $\overline{A}$ 看作有限子 A-代数的滤增归纳极限，$\overline{A} = \varinjlim(A_{j})_{j\in J}$。置 $X_{j} = \operatorname{Spec}(A_{j})$，并令 $G_{j}$ 为 $X_{j} - \operatorname{Nor}(X_{j})$ 在 X 中的像。

**a)** $\operatorname{Nor}(\mathbf{X}_j)$ 在 $\mathbf{X}_j$ 中是开的。（使用习题 25。）

**b)** $G_{j}$ 在 X 中是闭的。

**c)** 存在一个指标 $j_0 \in J$，使得 $G_{j_0} = \bigcap G_j$。

$d)$ 令 $\mathfrak{p} \in \operatorname{Spec}(\mathbf{A})$。则对于充分大的 $j \in \mathrm{J}$，$\mathbf{G}_j$ 不包含 $\mathfrak{p}$。

**e)** $\overline{\mathbf{A}}$ 是有限 A-代数。

## 解答

**a)** $A_j$ 为有限 $A$-代数，故 Noether。由于在 $f$ 处局部化后 $A[1/f]$ 已整闭，$A_j[1/f]=A[1/f]$。由习题 25，$\operatorname{Nor}(X_j)$ 开。

**b)** 有限整态射是闭映射，故 $G_j$ 为闭集。

**c)** 这些闭集随 $j$ 递减。确实，若 $\mathfrak p\notin G_j$，则 $(A\setminus\mathfrak p)^{-1}A_j$ 在每个极大理想处整闭（各极大理想都在 $\mathfrak p$ 上），于是本身整闭，已等于 $(A\setminus\mathfrak p)^{-1}\overline A$。故同样适用于包含 $A_j$ 的每个 $A_i$。Noether 空间的闭集满足降链条件，取此滤过族的一个极小项；由滤过性它就是全体之交。

**d)** 取包含 $\mathfrak p$ 的极大理想 $\mathfrak m$。按假设 $\overline A_{\mathfrak m}$ 的有限个 $A_{\mathfrak m}$-模生成元的分子可全部取在某个 $A_j$ 中。故 $(A_j)_{\mathfrak m}=\overline A_{\mathfrak m}$，再局部化得 $(A_j)_{\mathfrak p}=\overline A_{\mathfrak p}$，因而 $\mathfrak p\notin G_j$。此结论随 $j$ 增大保持。

**e)** 由 c), d)，有 $G_{j_0}=\varnothing$。故 $A_{j_0}$ 在所有素理想处正规，从而它是整闭整环。它和 $A$ 有相同分式域，且位于 $A$ 与 $\overline A$ 之间，所以 $A_{j_0}=\overline A$。这是有限 $A$-代数。

---
