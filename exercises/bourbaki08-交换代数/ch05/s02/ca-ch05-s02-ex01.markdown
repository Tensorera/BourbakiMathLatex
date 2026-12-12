## 题面

**第 1 题**

给出一个单射环同态 $\rho: \mathbf{A} \to \mathbf{B}$ 的例子，使 $\mathbf{B}$ 是有限 A-代数，映射 $^a\rho: \operatorname{Spec}(\mathbf{B}) \to \operatorname{Spec}(\mathbf{A})$ 是满射，但 $\mathbf{B}$ 不是平坦 A-模。反之，给出一个忠实平坦 A-代数的例子，它是有限生成的，但不在 $\mathbf{A}$ 上整。

## 解答

取 $A=\mathbb Z$、$B=\mathbb Z\times\mathbb Z/2$，同态 $n\mapsto(n,\bar n)$ 单射，且 $B$ 是有限 $A$-模。第一投影 $B\to\mathbb Z$ 给出谱映射的截面，故谱映射满射。但 $B$ 有非零 $2$-挠，张量后不能保持 $2:\mathbb Z\to\mathbb Z$ 的单射，故不平坦。反向例子取任一域 $k$ 和 $k[X]$。后者是有限型且作为 $k$-模非零自由，故忠实平坦，然而未定元 $X$ 不整于 $k$。

---
