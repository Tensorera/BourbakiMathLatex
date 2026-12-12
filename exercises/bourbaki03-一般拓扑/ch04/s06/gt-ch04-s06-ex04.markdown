## 题面

设 $f$ 是拓扑空间 $\mathbf{X}$ 上的一个下半连续函数，$\varphi$ 是 $f(\mathbf{E}) \subset \overline{\mathbf{R}}$ 上的一个递增下半连续函数。试证：$\varphi \circ f$ 在 $\mathbf{X}$ 上是下半连续的。

## 解答

设 $c<\varphi(f(a))$。由 $\varphi$ 的下半连续性，存在 $f(X)$ 中 $f(a)$ 的邻域 $W$，其上 $\varphi>c$。若 $W$ 含所有不超过 $f(a)$ 的值，则由单调性 $\varphi>c$ 已在整个值域成立。否则由子空间的序拓扑邻域基，存在实数 $b<f(a)$，使 $b<t\le f(a)$ 且 $t\in f(X)$ 时 $t\in W$。再用单调性，对值域中所有 $t>b$ 都有 $\varphi(t)>c$。由 $f$ 的下半连续性，$f>b$ 在 $a$ 的邻域中成立，故复合下半连续。

---
