## 题面

设 E 是一个幺半群，S 是 E 的一个满足消去律且满足 III，第 121 页，习题 17 的假设的子半群，因而存在一个“分式幺半群” $\overline{\mathbf{E}}$ 以及一个单同态 $\varepsilon: \mathbf{E} \to \overline{\mathbf{E}}$ 。设 A 是一个交换环。由 $\varepsilon$ 可导出幺半群代数的一个同态 $u: \mathbf{A}^{(\mathbf{E})} \to \mathbf{A}^{(\overline{\mathbf{E}})}$ ，它使我们可以把 $\mathbf{A}^{\overline{\mathbf{E}}}$ 视为左 $\mathbf{A}^{(\mathbf{E})}$ -模。证明这个模在 $\mathbf{A}^{(\mathbf{E})}$ 上是平坦的（将 $\mathbf{A}^{\overline{\mathbf{E}}}$ 写成秩为 1 的自由 $\mathbf{A}^{(\mathbf{E})}$ -模的滤过归纳极限）。

## 解答

在分式幺半群中每个元素可写成右分式 $x s^{-1}$。对 $s\in S$，取 $A$-线性张成 $E s^{-1}$ 的左子模 $P_s$，映射 $A^{(E)}\to P_s,\ a\mapsto a s^{-1}$ 同构（$s^{-1}$ 可逆且 $E$ 已嵌入）。分式构造的右 Ore 条件给任意有限组分母一个共同右分母，所以相应的 $P_s$ 按包含滤过。每个群代数元素只有有限支撑，故落在某个 $P_s$ 中。这样目标代数作为左模是这些秩一自由模的滤过并，从而平坦。题目的无括号上标应读为有限支撑的幺半群代数。

---
