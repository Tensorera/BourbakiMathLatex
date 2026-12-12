## 题面

**第 5 题**

设 A 是满足条件 (R1) 和 (S2) 的诺特环。

**a)** 证明 A 是约化的。

**b)** 设 $a$ 是 A 的一个可消去元素。如果 A 的一个元素 $x$ 的像在 $\mathbf{A}_{\mathfrak{p}}$ 中属于 $a\mathbf{A}_{\mathfrak{p}}$，且这对于每个 $\mathfrak{p} \in \operatorname{Ass}_{\mathbf{A}}(\mathbf{A}/a\mathbf{A})$ 都成立，则 $x$ 属于 $a\mathbf{A}$。（使用 IV，§ 2，第 3 号，命题 5。）

**c)** 证明 A 在其总分式环 R 中是整闭的。（若 $a, b, c_{1}, \ldots, c_{n}$ 是 A 中满足以下条件的元素

**(i)** $b$ 在 A 中是可消去的，

**(ii)** $(b^{-1}a)^{n} + c_{1}(b^{-1}a)^{n-1} + \cdots + c_{n} = 0$ 在 R 中，则依次证明有 $a \in bA_{\mathfrak{p}}$，其中 $\mathfrak{p}$ 遍历 A 中的每个高度为 1 的素理想，进而 $a \in bA$。）

**d)** 证明 A 是正规的。（注意 R 中的幂等元在 A 上是整的。）

## 解答

**a)** $A$ 到 $\prod_{\mathfrak p\in\operatorname{Ass}_A A}A_{\mathfrak p}$ 的自然映射单射。依 (S2)，各指标是极小素理想；由 (R1)，相应局部环为域。因此 $A$ 既约。

**b)** 对 $M=A/aA$ 同样有单射 $M\to\prod_{\mathfrak p\in\operatorname{Ass}_A M}M_{\mathfrak p}$。确实，任取非零 $m\in M$，其循环子模有相关素理想 $\mathfrak p$，它也相关于 $M$，且 $m$ 在 $M_{\mathfrak p}$ 中非零。应用于 $x$ 的类即得所求。

**c)** 若 $a/b$ 在 $A$ 上整，则在每个高度 $1$ 的局部环也整（$b$ 的像仍正则）。根据 (R1) 和习题 2，这些局部环为离散赋值环，故 $a\in bA_{\mathfrak p}$。此外，$\operatorname{Ass}(A/bA)$ 由 (S2) 只含 $bA$ 上极小的素理想，它们由主理想定理及 $b$ 不在任何极小素理想中而具有高度 $1$。由 b) 得 $a\in bA$。

**d)** Noether 既约环的总分式环是极小素理想处各分式域的积：先以正则元局部化，素避让表明所得环仅有极小素理想，从而为零维既约 Noether 环。积环中的标准幂等元在 $A$ 上整，故由 c) 均属于 $A$，将 $A$ 分解成各嵌于一个域的因子。各因子在其分式域中亦整闭（整关系可在积的其他分量取零）。所以每个素理想下的局部环是某整闭整环的局部化，即 $A$ 正规。

---
