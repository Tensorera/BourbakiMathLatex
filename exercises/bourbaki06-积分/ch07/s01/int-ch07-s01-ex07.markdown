## 题面

7. 设 G 为局部紧群，$\beta$ 为 G 上的左 Haar 测度，A 为 G 的一个子集，B 为 G 的一个相对紧的 $\beta$-可积子集，且 $\beta(\mathrm{B}) > 0$。证明，若 $\mathbf{A} \cdot \mathbf{B}$ 的紧子集对于 $\beta$ 具有有界测度，则 $\mathbf{A}$ 是相对紧的。（仿照命题 2 的论证。）

## 解答

由内正则性选紧集 $C\subset B$ 使 $\beta(C)>0$。若 $A$ 不相对紧，可递归选 $a_1,a_2,\ldots\in A$，每次令新 $a_j$ 避开 $\bigcup_{i<j}a_iCC^{-1}$，这是紧集，故不能包含 $A$。如此 $a_iC$ 两两不交，因为 $a_ix=a_jy$ 会给出 $a_j\in a_iCC^{-1}$。于是任取 $N$，紧集 $\bigcup_{i=1}^N a_iC$ 包含于 $AB$，测度为 $N\beta(C)$。这违反题设的统一上界，所以 $A$ 相对紧。

---
