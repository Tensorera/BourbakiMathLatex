## 题面

**第 9 题**

在 § 2 的习题中，$p$ 是一个固定的素数。若 $a$ 是环 A 的理想，则用 $a^p$ 表示由元素 $a^p$（其中 $a$ 取遍 $a$）所生成的理想。

设 $k$ 是特征为 $p$ 的域，$\mathbf{C}_k$ 是无限长度的 $p$-环（以 $k$ 为剩余域）。设 A 是分离且完备的局部环，$u: \mathbf{C}_k \to \mathbf{A}$ 是局部同态，使得由 $u$ 通过过渡到商得到的同态使 A 的剩余域 K 成为 $k$ 的可分扩张。设 $\mathbf{C}_{\mathbf{K}}$ 是以 K 为剩余域的无限长度 $p$-环。证明存在局部同态 $i: \mathbf{C}_k \to \mathbf{C}_{\mathbf{K}}$ 与 $v: \mathbf{C}_{\mathbf{K}} \to \mathbf{A}$，使得 $u = v \circ i$，且 $v$ 通过过渡到商在 K 上诱导恒等映射。

## 解答

记剩余嵌入为 $k\subset K$。由可分性的 $p$-独立性判别，$K^p$ 与 $k$ 在 $k^p$ 上线性无交；所以 $k$ 的 $p$-基 $(\xi_\lambda)$ 在 $K$ 中仍为 $p$-独立族，可延充为 $K$ 的 $p$-基。选取 $\xi_\lambda$ 在 $C_k$ 中的提升 $x_\lambda$，及延充后的基在 $C_K$ 中的提升 $y_\lambda,y_\mu$。应用习题 4 构造 $i:C_k\to C_K$，提升剩余嵌入并送 $x_\lambda$ 到 $y_\lambda$。又取基中新加入元素在 $A$ 中的任意提升；用 $u(x_\lambda)$ 和这些新提升，构造提升 $\operatorname{id}_K$ 的 $v:C_K\to A$。两者都因剩余映射为域嵌入而是局部同态。$vi$ 与 $u$ 的剩余映射和各 $x_\lambda$ 的像相同，习题 4 的唯一性给出 $u=vi$。

---
