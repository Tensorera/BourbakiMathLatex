## 题面

a) 设 $f$ 是连续映射 $(x, y) \to xy$ (从 $\mathbf{R} \times \mathbf{R}$ 到 $\mathbf{R}$ 中)。证明映射 $x \to f(x, .)$ (从 $\mathbf{R}$ 到 $\mathcal{C}_u(\mathbf{R}; \mathbf{R})$ 中)不是连续的。

b) 设 X、Y 是两个拓扑空间，Z 是一致空间，$f: \mathbf{X} \times \mathbf{Y} \to \mathbf{Z}$ 是一个映射。证明若 $f(x, .)$ 对一切 $x \in \mathbf{X}$ 在 Y 上连续，且映射 $x \to f(x, .)$ (从 X 到 $\mathcal{C}_u(Y; \mathbf{Z})$ 中)连续，则 $f$ 在 $\mathbf{X} \times \mathbf{Y}$ 上连续。

## 解答

**(a)** 对任意 \(x\ne x_0\)，
\(\sup_{y\in\mathbf R}|xy-x_0y|=+\infty\)，所以没有任何 \(x_0\) 的非平凡邻域能使相应截面与 \(f(x_0,\cdot)\) 一致接近。这说明不连续。

**(b)** 固定 \((x_0,y_0)\)，给定伴随 \(V\) 取对称 \(W^2\subset V\)。由截面映射关于一致拓扑的连续性，在 \(x_0\) 的某个邻域中，对所有 \(y\) 都有 \((f(x,y),f(x_0,y))\in W\)。由固定 \(x_0\) 的截面连续性，在 \(y_0\) 的邻域中有 \((f(x_0,y),f(x_0,y_0))\in W\)。在这两个邻域的积上合并即得 \((f(x,y),f(x_0,y_0))\in V\)，故 \(f\) 联合连续。

---
