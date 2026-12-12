## 题面

设 $f$ 是拓扑空间 $\mathbf{X}$ 到拓扑空间 $\mathbf{X}'$ 中的一个映射。证明以下命题等价：

a) $f$ 在 $\mathbf{X}$ 上是连续的。

b) 对每个子集 $\mathbf{A}'$，有 $\mathbf{X}', f^1 (\mathring{\mathbf{A}}') \subset (f^1 (\mathbf{A}'))^0$。

c) 对每个子集 $\mathbf{A}'$，有 $\mathbf{X}', \overline{f}^1 (\mathbf{A}') \subset \overline{f}^1 (\overline{\mathbf{A}}')$。

用一个例子证明：若 $f$ 连续，集合 $\overline{f}^1 (\mathbf{A}')$ 与 $\overline{f}^1 (\overline{\mathbf{A}}')$ 仍可以不同。

## 解答

原页的 (c) 是 $\overline{f^{-1}(A')}\subset f^{-1}(\overline{A'})$，左边在取逆像以后再取闭包。连续时 $f^{-1}(\operatorname{int}A')$ 是 $f^{-1}(A')$ 中的开集，而 $f^{-1}(\overline{A'})$ 是包含 $f^{-1}(A')$ 的闭集，故有 (b)、(c)。反之，在 (b) 中取 $A'$ 开，便得其逆像开；在 (c) 中取 $A'$ 闭，便得其逆像闭。两者各自都推出连续性。例取 $f:\mathbb R\to\mathbb R$ 恒等于 $0$，$A'=(0,1)$。左边为空，右边是整个 $\mathbb R$。

---
