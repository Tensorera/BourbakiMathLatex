## 题面

¶ a) 设 X 为豪斯多夫空间，$\mathfrak{G}$ 为 X 的拓扑。证明：X 是绝对闭的（习题 18）当且仅当半正则拓扑 $\mathfrak{G}^*$（与 $\mathfrak{G}$ 相伴随）（ $\S$ 8，习题 20）是某个极小空间的拓扑（习题 19）。

b) 若 $\mathfrak{C}$ 是完全豪斯多夫的（习题 20），则 $\mathfrak{C}_{*}$ 也是（利用 § 8 习题 20）。由此推出，绝对闭的正则空间是紧的。

## 解答

**(a)** 若 $\mathfrak G$ 绝对闭，则同底集上由较粗 Hausdorff 拓扑 $\mathfrak G^*$ 得到的连续像也绝对闭（习题 18(c)）。半正则的绝对闭空间极小：若一个开滤子基的唯一聚点 $x$ 不是极限，取 $x$ 的正则开邻域 $U$，没有基成员包含于它。每个基成员开且不含于 $\operatorname{int}\overline U=U$，故都遇 $X\setminus\overline U$。把该开集添入滤子基而保持有限交性质。绝对闭给新基的聚点，它是原基的聚点，又不在 $U$，矛盾。于是由习题 19 极小。

反过来若 $\mathfrak G^*$ 极小，它绝对闭。给 $\mathfrak G$ 的开覆盖 $(U_i)$，其正则化 $\operatorname{int}_{\mathfrak G}\overline{U_i}^{\,\mathfrak G}$ 是 $\mathfrak G^*$ 开覆盖。有限个这类开集的 $\mathfrak G^*$-闭包覆盖；由 §8 习题 20(b)，这些闭包恰是原 $U_i$ 的 $\mathfrak G$-闭包。故 $\mathfrak G$ 亦绝对闭。

**(b)** 对异点取 $\mathfrak G$ 下不交闭邻域，取其内部 $U,V$。两内部在 $\mathfrak G^*$ 中的闭包仍是原来的闭包，故互不相交；因为正则化 $\operatorname{int}_{\mathfrak G}\overline U^{\,\mathfrak G}$ 含相应点并在 $\mathfrak G^*$ 中开，这两个闭包也是 $\mathfrak G^*$ 的闭邻域。若原空间正则，则 $\mathfrak G=\mathfrak G^*$。它绝对闭时依 (a) 极小，再用习题 20(b) 完全 Hausdorff 的极小空间紧。

---
