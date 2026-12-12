## 题面

设 X, Y 为两个拓扑空间，G 是 $X \times Y$ 中映射 $f: X \to Y$ 的图像。证明：对每个 $x \in X$，f 在 x 处的聚点所成的集就是 $\overline{\mathbf{G}}(x)$，即 $\overline{\mathbf{G}}$（G 在 $X \times Y$ 中的闭包）在 x 处的截口。

## 解答

$y$ 是 $f$ 在 $x$ 处的聚点，当且仅当对 $x,y$ 的任意邻域 $U,V$ 有 $f(U)\cap V\ne\varnothing$。这等价于 $U\times V$ 遇图像 $G$。由积邻域基，又等价于 $(x,y)\in\overline G$，即 $y\in\overline G(x)$。

---
