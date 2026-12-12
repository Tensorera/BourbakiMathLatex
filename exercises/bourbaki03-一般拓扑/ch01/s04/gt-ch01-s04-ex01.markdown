## 题面

设 X, Y 是两个拓扑空间，A 是 X 的子集，B 是 Y 的子集。证明 $\mathrm{Fr}(\mathbf{A} \times \mathbf{B}) = (\mathrm{Fr}(\mathbf{A}) \times \overline{\mathbf{B}}) \cup (\overline{\mathbf{A}} \times \mathrm{Fr}(\mathbf{B}))$。

## 解答

积的闭包为 $\overline A\times\overline B$，积的内部为 $\operatorname{int}A\times\operatorname{int}B$，两者都由基本开矩形的定义检验。从前者扣除后者，按第一坐标不在 $\operatorname{int}A$ 或第二坐标不在 $\operatorname{int}B$ 分解，便得右式。

---
