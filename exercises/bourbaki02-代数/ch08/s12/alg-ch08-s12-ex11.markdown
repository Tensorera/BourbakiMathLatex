## 题面

¶ 设 A 与 B 是 K-代数；假设环 A 与 B 都是本原的，且它们各自的底座 s 与 t（VIII, 第 130 页，习题 8）不化为 0。设 D（相应地，E）是 A（相应地，B）的一个极小左理想 a（相应地，b）的交换子；假设代数 D ⊗ E 是单的。证明 A ⊗ B 是一个以 s ⊗ t 为底座的本原环（注意到 (A ⊗ B)-模 a ⊗ b 是有限长度的同型模；利用 VIII, 第 131 页的习题 9, a)）。

## 解答

取极小左理想 $\mathfrak a=Ae,\mathfrak b=Bf$，其中 $e,f$ 为秩一幂等元，本原环非零底座的性质保证可这样取。因 $A,B$ 本原，各极小左理想都同构于相应环的忠实单模。故各自到 $\operatorname{End}_K(\mathfrak a)$、$\operatorname{End}_K(\mathfrak b)$ 的作用单射。张量后仍单射，而且张量的算子在 $\mathfrak a\otimes_K\mathfrak b$ 上的自然作用也单射，因为域上有限和的各张量系数可用评估及线性泛函分离。因此 $\mathfrak a\otimes\mathfrak b$ 是忠实的 $A\otimes B$ 模。

按 §12 第 5 号的单模张量定理，此模的子模格与 $D\otimes E$ 的右理想格等同，且在 $D\otimes E$ 为单阿廷环时是有限长同型模。于是它是某一个单模的有限个副本的直和；由忠实性，这个单模本身忠实。所以 $C=A\otimes B$ 本原。

$C(e\otimes f)=\mathfrak a\otimes\mathfrak b$ 已半单，故它及其所有右乘像都在 $C$ 的底座内。因此
$$
C(e\otimes f)C=(AeA)\otimes(BfB)=\mathfrak s\otimes\mathfrak t
$$
包含于底座，因为各因子的底座是由任一极小左理想两侧生成的理想。反之，本原环的每个非零双边理想都包含每个极小左理想。事实上，任一极小左理想都同构于忠实单模，非零双边理想对该左理想作用非零，作用空间作为单模的子模必为整个左理想，且落在该双边理想内。应用于上式的非零理想，得到底座恰为 $\mathfrak s\otimes\mathfrak t$。

---
