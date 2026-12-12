## 题面

**第 2 题**

设 A 为正则环，p 为 A 的一个素理想。证明 A 关于 p-进拓扑的完备化是整环。

## 解答

Noether 正则环的理想进完备化仍正则（本节命题 4 的推论）。Noether 正则环是有限个正规整环的直积：其局部环为整环，故任意两不同不可约分支不相交，而有限支撑分解给这些直因子。记完备化为 $\widehat A$。$\mathfrak p\widehat A$ 在 Jacobson 根中，因为对其中元素 $x$，级数 $1+x+x^2+\cdots$ 在完备化收敛并给 $1-x$ 的逆。故每个非零直因子模去该理想后仍非零。又 $\widehat A/\mathfrak p\widehat A\simeq A/\mathfrak p$ 是整环，所以只能有一个直因子，$\widehat A$ 即整环。

---
