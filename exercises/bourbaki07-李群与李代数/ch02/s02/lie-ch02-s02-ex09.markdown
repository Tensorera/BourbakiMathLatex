## 题面

**第 9 题** ¶

设 $\mathfrak{g} = \bigoplus_{n \geqslant 1} \mathfrak{g}_n$ 是一个分次李代数。若 $\mathfrak{h}$ 是 $\mathfrak{g}$ 的分次子代数，且 $\mathfrak{g} = \mathfrak{h} + [\mathfrak{g}, \mathfrak{g}]$，证明 $\mathfrak{h} = \mathfrak{g}$。若 $(x_i)$ 是 $\mathfrak{g}$ 的齐次元素族，则推出 $(x_i)$ 是生成族，当且仅当 $x_i$ 在 $\mathfrak{g}/[\mathfrak{g}, \mathfrak{g}]$ 中的像生成 $\mathfrak{g}/[\mathfrak{g}, \mathfrak{g}]$。

若 K 是 g 在其上平凡作用的域，且 $\mathrm{H}^{2}(\mathfrak{g},\mathbf{K})=\{0\}$，证明族 $(x_{i})$ 是基本族，当且仅当 $x_{i}$ 在 g/[g, g] 中的像构成这个向量空间的一组基。（使用习题 8。）†

## 解答

对次数 $n$ 归纳。因 $\mathfrak h$ 为分次子代数，任一 $\mathfrak g_n$ 的元素按假设可写为 $\mathfrak h_n$ 中元素与有限个括号 $[\mathfrak g_i,\mathfrak g_j]$ 中元素的和，其中 $i+j=n$ 且 $i,j\ge1$。归纳给出每个这样的 $\mathfrak g_i,\mathfrak g_j$ 已在 $\mathfrak h$ 中，故 $\mathfrak g_n=\mathfrak h_n$。取 $\mathfrak h$ 为所给齐次元素生成的分次子代数，就得到关于生成族的充要条件。

若 $K$ 是域且 $H^2(\mathfrak g,K)=0$，设各 $x_i$ 的像为交换化的一组基。由已经证明的结论，从以 $X_i$ 为生成元的自由李代数到 $\mathfrak g$ 的映射 $X_i\mapsto x_i$ 是满射。交换化上的映射是同构，所以原映射的核包含在自由李代数的导出代数中；第 8 题遂给出核为零。这证明是基本族。反向自由生成元的交换化是以这些生成元为基的自由交换李代数，故结论成立。

---
