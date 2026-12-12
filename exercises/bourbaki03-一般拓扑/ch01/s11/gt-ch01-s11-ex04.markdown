## 题面

设 X 为至少有两个点的连通空间。

a) 设 A 为 X 的连通子集，B 为 $\mathbb{C}\mathbf{A}$ 的一个在 $\mathbb{C}\mathbf{A}$ 中既开又闭的子集。证明：$\mathbf{A} \cup \mathbf{B}$ 是连通的。（把 §3 习题 5 应用于 $\mathbf{Y} = \mathbf{A} \cup \mathbf{B}$ 与 $\mathbf{Z} = \mathbb{C}\mathbf{A}$。）

b) 设 A 为 X 的连通子集，B 为集 CA 的一个分支。证明：CB 是连通的[利用 a)]。

c) 由 b) 推出：存在 X 的两个连通子集 M、N，它们都异于 X，且满足 $M \cup N = X$ 与 $M \cap N = \varnothing$。

## 解答

**(a)** 若 $A\cup B$ 有非平凡开闭分割，连通的 $A$ 含于一侧，另一侧 $D$ 非空且含于 $B$。它在 $A\cup B$ 中开闭，也在 $X\setminus A$ 中开闭，因为 $B$ 在后者中开闭。由 §3 习题 5，$D$ 在 $X$ 中开闭，矛盾。（若 $A=\varnothing$，由 $X$ 连通，题中 $B$ 只能是空集或全体。）

**(b)** 设 $X\setminus B=U\sqcup V$ 有非平凡开闭分割，令 $A\subset U$。此处 $B$ 在 $X\setminus A$ 中闭。$V$ 在 $X$ 中开：对 $v\in V$ 先取原开邻域使其在 $X\setminus B$ 的迹含于 $V$，这个邻域避开 $A$，再在 $X\setminus A$ 中去掉闭集 $B$。考虑 $W=V\cup B$。若它有分割，把连通集 $B$ 放在其中一侧，另一侧 $D\subset V$ 非空。$D$ 因 $V$ 开而在 $X$ 中开；它在 $W$ 中闭，且闭包不会遇 $U$（因为 $V$ 在 $X\setminus B$ 中闭），故在 $X$ 中也闭。这违反连通性。故 $W$ 连通，但它严格包含 $B$ 且仍在 $X\setminus A$ 内，违反 $B$ 为分支。因此 $X\setminus B$ 连通。

**(c)** 取 $a\in X$，令 $B$ 为 $X\setminus\{a\}$ 的任一非空分支。$B$ 与其补由 (b) 连通，彼此不交，且均非空。

---
