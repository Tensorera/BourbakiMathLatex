## 题面

**第 5 题**

设 $\mathrm{V}$、$\mathrm{W}$ 是域 $n + 1$ 上维数分别为 $n$ 和 $\mathbf{K}$ 的向量空间。证明 $\mathfrak{gl}(\mathbf{W})$ 同构于 $\mathfrak{sl}(\mathbf{V})$ 的一个子代数。（可设 W 是 $\mathrm{V}$ 的超平面。取 $e \in \mathbb{V}$，且 $e \notin \mathbb{W}$。对于 $x \in \mathfrak{gl}(\mathbf{W})$，令 $y(x)$ 为 $\mathfrak{gl}(\mathbf{V})$ 中延拓 $x$ 且满足 $y(e) = -\mathrm{Tr}(x).e$ 的元素。证明映射 $x \mapsto y(x)$ 是把 $\mathfrak{gl}(\mathbf{W})$ 同构到 $\mathfrak{sl}(\mathbf{V})$ 的一个子代数上的同构。）

## 解答

按原文，$V,W$ 是 $K$ 上维数分别为 $n+1,n$ 的向量空间。取分解 $V=W\oplus Ke$，定义
$$
y(x)=\operatorname{diag}(x,-\operatorname{Tr}x).
$$
它的迹为零，限制到 $W$ 即为 $x$，所以 $y$ 是单射。由于 $\operatorname{Tr}[x,x']=0$，两个这样的分块矩阵的交换子为 $\operatorname{diag}([x,x'],0)=y([x,x'])$。

---
