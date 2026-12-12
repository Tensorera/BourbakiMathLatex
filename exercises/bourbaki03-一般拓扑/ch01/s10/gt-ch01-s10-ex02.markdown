## 题面

设 $f: \mathbf{X} \to \mathbf{Y}$ 为逆紧映射，$\mathbf{A}$ 为 $\mathbf{X}$ 的子空间。证明：若 $\mathbf{A} = \overline{f}^1(f(\mathbf{A})) \cap \overline{\mathbf{A}}$，则限制 $f|_{\mathbf{A}}$ 是 $\mathbf{A}$ 到 $f(\mathbf{A})$ 中的逆紧映射。这一条件是否必要？

## 解答

先把 $f$ 限制到 $f^{-1}(f(A))\to f(A)$，仍逆紧（正文第 1 目命题 3）。题设恰说 $A$ 在新定义域中是相对闭的，所以其包含映射逆紧，取复合即得。条件不必要：从二点不分离空间到单点的常值映射逆紧，而任一单点 $A$ 的限制也逆紧，虽 $\overline A=X=f^{-1}(f(A))$。

---
