## 题面

**第 14 题** ¶

设 K 为交换域，C 为环 K[X, Y]，p 为 C 的极大理想 CX + CY，A 为局部环 C $_{p}$，m 为其极大理想，$\hat{A}$ 为 A 的完备化，它被识别为形式幂级数环 K[[X, Y]]（第 4 节，命题 8）。令 B 为 $\hat{A}$ 的子环，由形如 Xf(X, Y) + (P(Y)/Q(Y)) 的形式幂级数组成，其中 $f \in \hat{A}$，且 P 和 Q 是 K[Y] 中满足 Q(0) ≠ 0 的两个多项式。

**(a)** 证明 $\mathbf{A} \subset \mathbf{B}$，$\mathbf{B}$ 是极大理想 $\mathfrak{n}$ 等于 $\mathbf{B}\mathfrak{m}$ 的局部环，且对每个整数 $\mathfrak{n}^k = \mathbf{B} \cap \hat{\mathfrak{m}}^k$，$k \geqslant 1$；因此 $\mathbf{B}$ 在 $\hat{\mathbf{A}}$ 中处处稠密，且 $\mathbf{B}$-进拓扑在 $\hat{\mathfrak{m}}$ 上诱导到 $\hat{\mathbf{A}}$ 的拓扑是 $\mathfrak{n}$-进拓扑。

**(b)** 证明 B 中由所有形如 $\mathbf{X}f(\mathbf{Y})$ 的元素生成的理想 b（其中 $f(\mathbf{Y}) \in \mathbf{K}[[\mathbf{Y}]]$）不是有限生成的（参见~代数，第 V 章，第 5 节，习题 13），因而 B 不是 Noether 环，尽管 B/n 和 $\mathrm{gr}(\mathbf{B}) = \mathrm{gr}(\hat{\mathbf{A}})$ 是 Noether 环且理想 n 是有限生成的；$b = B \cap \hat{A}X$，b 是主理想（非闭）BX 在 B 中的闭包；最后 B 不是平坦 A-模，且 $\hat{B} = \hat{A}$ 不是平坦 B-模（使用第一章，第 3 节，第 5 节，命题 9）。

**(c)** 设 $f(\mathbf{Y})$ 为 $\mathbf{K}[[\mathbf{Y}]]$ 中的可逆形式幂级数，但不是 $\mathbf{K}(\mathbf{Y})$ 中的元素。若 $c$ 是 $\mathbf{B}$ 中由 $\mathbf{X}$ 和 $\mathbf{X}f(\mathbf{Y})$ 生成的理想 $c$，证明 $n$-进拓扑在 $c$ 上严格细于 $n$-进拓扑在 $\mathbf{B}$ 上诱导的拓扑。证明典范映射 $\hat{\mathbf{B}} \otimes_{\mathbf{B}} c \to \hat{c}$（其中 $\hat{c}$ 是 $c$ 关于 $n$-进拓扑的完备化）不是单射（考察 $f(\mathbf{Y}) \otimes \mathbf{X}$ 和 $1 \otimes \mathbf{X}f(\mathbf{Y})$ 的像；为证明这两个元素在 $\hat{\mathbf{B}} \otimes_{\mathbf{B}} c$ 中不同，将此张量积看作张量积 $\hat{\mathbf{B}} \otimes_{\mathbf{K}(\mathbf{Y})} c$ 的商）。

**(d)** 设 $f_{1}(\mathbf{Y}), f_{2}(\mathbf{Y})$、$\mathbf{K}[[\mathbf{Y}]]$ 为 $1, f_{1}$ 中的两个可逆形式幂级数，使得 1、$f_{2}$ 和 $\mathbf{K}(\mathbf{Y})$ 在 $c_{1}, c_{2}$ 上线性无关。令 $\mathbf{B}$、$\mathbf{X}f_{1}(\mathbf{Y})$ 分别为 $\mathbf{X}f_{2}(\mathbf{Y})$ 中由 $c_{1}$ 和 $c_{2}$ 生成的主理想；c＿1 和 c＿2 上的 n-进拓扑分别与由 $\mathbf{B}$ 上拓扑诱导的拓扑相同，而这些理想在 $\hat{\mathbf{A}} = \hat{\mathbf{B}}$ 中的闭包都与 $\hat{\mathbf{A}}\mathbf{X}$ 的主理想 $\hat{\mathbf{A}}$ 相同。推出 $c_{1} \cap c_{2}$ 在 $\hat{\mathbf{A}}$ 中的闭包不等于 $\bar{c}_{1} \cap \bar{c}_{2}$，且 $c_{1}: c_{2}$ 的闭包不等于 $\bar{c}_{1}: \bar{c}_{2}$。

## 解答

---
