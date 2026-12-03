## 题面

a) 设 K 是一个域，f 是 K[X] 中的一个可分多项式，且 N 是 f 的一个分裂域。证明对于群 $\operatorname{Gal}(N/K)$ 而言，要使它在 f 于 N 中的根集上可迁地作用，当且仅当 f 在 K[X] 中不可约.

b) 进一步假设 $f$ 在 $\mathbf{K}[\mathbf{X}]$ 中不可约；设 $x$ 是 $f$ 在 $\mathbf{N}$ 中的一个根。要使得不存在域 $\mathbf{E}$ 满足 $\mathbf{K} \subset \mathbf{E} \subset \mathbf{K}(x)$ 且异于 $\mathbf{K}$ 和 $\mathbf{K}(x)$ ，其充分必要条件是 $\operatorname{Gal}(\mathbf{N} / \mathbf{K})$ 作为 $f$ 在 $\mathbf{N}$ 中的根集上的传递置换群应当是本原的（I，第 142 页，习题 13）。

## 解答

**(a)** 分裂域 $N/K$ 有限 Galois。每个不可约因子的根正是在 $N/K$ 下的一条轨道，因为同一极小多项式的根之间的嵌入可延拓到分裂域的自同构，而自同构不能改变极小多项式。因此非恒定可分 $f$ 的根集只有一条轨道，恰当且仅当 $f$ 不可约。

**(b)** 令 $G=\operatorname{Gal}(N/K)$、$H=\operatorname{Gal}(N/K(x))$。根集这项传递作用等同于 $G$ 在左陪集 $G/H$ 上的作用。含 $H$ 这个基点的不变块对应于中间子群 $H\le J\le G$：$J/H$ 是块，反过来，一个块的集合稳定子 $J$ 满足该块正为 $J/H$。事实上，对其中任一点 $gH$，$g$ 平移的块与原块相交，于是相等。故本原性恰是 $H,G$ 之间没有真中间子群。由 Galois 对应，这等价于没有题述真中间域。

---
