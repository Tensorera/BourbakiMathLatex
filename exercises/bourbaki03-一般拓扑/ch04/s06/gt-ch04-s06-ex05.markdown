## 题面

设 $f$ 是拓扑空间 $\mathbf{X}$ 上的一个下半连续函数。试证：若 $\mathbf{A}$ 是 $\mathbf{X}$ 的任一非空子集，则 $\sup f(\overline{\mathbf{A}}) = \sup f(\mathbf{A})$ 。

## 解答

若 $a\in\overline A$ 且 $t<f(a)$，开集 $\{f>t\}$ 包含 $a$，故与 $A$ 相交。因此 $t\le\sup f(A)$，对所有 $t<f(a)$ 得 $f(a)\le\sup f(A)$，含无穷值时也成立。结合 $A\subset\overline A$ 即得两上确界相同。

---
