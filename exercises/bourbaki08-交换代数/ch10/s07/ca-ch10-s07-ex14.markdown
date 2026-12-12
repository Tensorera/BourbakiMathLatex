## 题面

**第 14 题** ¶

设 A 为局部 Grothendieck 环。证明 A 中使环 $A_{p}$ 正则的素理想 p 所成的集合在 $\operatorname{Spec}(A)$ 中是开的（设 $\widehat{A}$ 为 A 的完备化；将利用习题 5、VIII, § 5 习题 16，以及典范映射 $\operatorname{Spec}(\widehat{A}) \to \operatorname{Spec}(A)$ 是开的这一事实）。

## 解答

$\widehat A$ 是完备 Noether 局部环，其正则点构成开集（习题 5）。$A\to\widehat A$ 忠实平坦且绝对正则，所以对任一 $\mathfrak q$ 及缩回 $\mathfrak p$，由 §6 习题 4 的局部判据，
$A_\mathfrak p$ 正则当且仅当 $(\widehat A)_\mathfrak q$ 正则。因此上面的开集正是原正则点集的全逆像。忠实平坦的仿射谱映射是商映射（fpqc 开集下降），所以全逆像开蕴涵原集开。只需用这一商拓扑性质。

---
