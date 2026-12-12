## 题面

**第 1 题**

设 K 为交换域，A 为二元不定元上的多项式环 K[X, Y]，且 $a_{n}$ 为 A 中的主理想 $(XY^{n})$；序列 $(a_{n})_{n\geqslant1}$ 与 $a_{0}=A$ 一起构成 A 上的穷竭且分离滤过。设 b 为 A 的主理想 (X)；证明 A 上的拓扑在 b 上诱导出的拓扑严格粗于由 A 上的滤过在 b 上相应的滤过所定义的拓扑（从而后一个滤过当然不同于由 A 上的滤过诱导的滤过）。

## 解答

$XY^nA\subset\mathfrak b$，故子空间拓扑的零邻域基是 $\mathfrak b\cap\mathfrak a_n=XY^nA$（$n\ge1$）。由环滤过导出的模滤过是 $\mathfrak a_n\mathfrak b=X^2Y^nA$，所以其拓扑较细。固定 $n\ge1$，任一 $XY^mA$ 都含 $XY^m\notin X^2Y^nA$，故 $X^2Y^nA$ 不是子空间拓扑的零邻域。这证明严格性。

---
