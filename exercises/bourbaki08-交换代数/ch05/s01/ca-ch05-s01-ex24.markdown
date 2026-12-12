## 题面

**第 24 题**

设 $\Delta$ 为一个以加法记的无扭交换群。设 A 为交换环，B 为交换 A-代数，$h\colon\mathbf{A}\to\mathbf{B}$ 为定义 B 上代数结构的环同态。那么 $h^{(\Delta)}\colon\mathbf{A}^{(\Delta)}\to\mathbf{B}^{(\Delta)}$（《代数》

第二章 § 11 习题 1）是代数 $\mathbf{A}^{(\Delta)}$（群 $\Delta$ 关于 $\mathbf{A}$ 的代数）到代数 $\mathbf{B}^{(\Delta)}$（群 $\Delta$ 关于 $\mathbf{B}$ 的代数）的一个（环）同态。设 $\mathbf{P} = \sum_{\alpha \in \Delta} b_{\alpha} \otimes \mathbf{X}^{\alpha}$ 为 $\mathbf{B}^{(\Delta)}$ 的一个元素。证明：$\mathbf{P}$ 在 $\mathbf{A}^{(\Delta)}$ 上整，当且仅当每个元素 $b_{\alpha} \in \mathbf{B}$ 都在 $\mathbf{A}$ 上整。（化归到 $\Delta$ 是有限生成的情形，再化归到 $\Delta = \mathbf{Z}$ 的情形。）证明：若 $\mathbf{A}$ 是整环且整闭，则 $\mathbf{A}^{(\Delta)}$ 也整闭。

## 解答

若各 $b_\alpha$ 整于 $A$，则它们也作为常数整于 $A[\Delta]$；乘以 $X^\alpha$ 并求和仍整，得充分性。

反过来，取一个有限生成子群 $\Gamma\subset\Delta$，同时包含 $P$ 与一个给定整方程全部系数中的指标。因为无挠，$\Gamma$ 是有限秩自由群。取一个整线性形式 $\Gamma\to\mathbb Z$，在 $P$ 的有限支集上取互异值（在基下选择避开有限个超平面的整点）。代入群单项式后只须证明 Laurent 多项式 $\sum_{j=1}^m b_j X^{d_j}$ 整时各系数整，其中 $d_j$ 互异。

引入未定元 $t$，令 $A'$ 为 $A[t,t^{-1}]$ 在诸 $t^{|d_i-d_j|}-1$ 处的局部化，并置 $B'=B\otimes_A A'$。这是忠实平坦扩张：平坦性由多项式扩张及局部化得出，而每个素点上的纤维是一个非零的 Laurent 多项式局部化，因为被倒置的多项式在每个剩余域上都非零。将 $X$ 依次代为 $1,t,\ldots,t^{m-1}$，得 $m$ 个整于 $A'$ 的元素
$\sum_j b_j t^{i d_j}$。其 Vandermonde 矩阵行列式为诸 $t^{d_j}-t^{d_i}$ 的积，在 $A'$ 中可逆，故每个 $b_j$ 在 $B'$ 中的像整于 $A'$。由忠实平坦性整性下降：因为 $A[b_j]\otimes_A A'$ 是有限 $A'$-模，收集有限生成元表达式中的有限个 $A[b_j]$ 元素，它们张成的 $A$-子模的商张量后为零，故商本身为零。因此 $A[b_j]$ 有限于 $A$，即 $b_j$ 整于 $A$。

若 $A$ 为整闭整环，有限生成自由子群的群代数是整闭的 Laurent 多项式环。任意分式的分子、分母以及整方程的系数都落在同一有限生成子群的群代数中，故整元在该子环中；同时这些子环皆为整环，故其并 $A[\Delta]$ 为整闭整环。

---
