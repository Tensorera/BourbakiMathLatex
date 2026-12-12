## 题面

**第 16 题** ¶

沿用前一习题的记号，并将 B 识别为多项式环 A[U] 对素理想 $\mathfrak{p}$ 的商，该素理想由 $U^2 + U - \pi T(\pi T - 1)$ 生成。令 $\mathfrak{q}_i$ 为 A[U] 中满足 $\mathfrak{n}_i = \mathfrak{q}_i/\mathfrak{p}$ 的理想。则 $\operatorname{ht}(\mathfrak{q}_i) = 3$，$\operatorname{ht}(\mathfrak{p}) = 1$，且链 $\mathfrak{p} \subset \mathfrak{q}_1$ 是饱和的。特别地，A[U] 和 A[U]$_{\mathfrak{q}_1}$ 不是串联的。

## 解答

按第 15 题令 $u=\pi T-1$，则 $B=A[u]$。记评价映射 $A[U]\twoheadrightarrow B$ 的核为 $\mathfrak p$。因为 $u\in\operatorname{Frac}(A)$，正确的描述是
\[
\mathfrak p=(U-u)\operatorname{Frac}(A)[U]\cap A[U].
\]
题中的二次式确在 $\mathfrak p$ 中，但不生成它：在 $\operatorname{Frac}(A)[U]$ 中，它是 $(U-u)(U+1+u)$，而核局部化为首一次理想 $(U-u)$。这也表明原文若把这个二次主理想说成素理想，则不成立。

因 $\mathfrak p$ 收缩为零，所有在它下面的素理想在上述局部化中都保留，所以 $\operatorname{ht}(\mathfrak p)=1$。令 $\mathfrak m$ 为 $A$ 的极大理想，$u$ 在两个剩余域中的值分别是 $0,-1$，故 $\mathfrak q_1=(\mathfrak m,U)$、$\mathfrak q_2=(\mathfrak m,U+1)$。$A$ 中的一条长度二的链扩张到多项式环后，可在 $\mathfrak m A[U]$ 上再接 $\mathfrak q_i$，所以二者高度至少三；$\dim A[U]=3$ 给出等号。区间 $[\mathfrak p,\mathfrak q_1]$ 对应于 $B$ 中 $(0)\subset\mathfrak n_1$，因 $\operatorname{ht}\mathfrak n_1=1$ 而饱和。因此 $(0)\subset\mathfrak p\subset\mathfrak q_1$ 是长二饱和链；上面的长三链也因维数上界而饱和。它们同端点，在 $A[U]$ 及在 $\mathfrak q_1$ 处的局部化内均见证非串联性。

---
