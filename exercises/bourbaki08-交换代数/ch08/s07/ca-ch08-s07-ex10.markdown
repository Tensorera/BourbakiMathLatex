## 题面

**第 10 题**

设 A 为一个环。

**a)** 设 B 为整的 A-代数。证明对于 A 的每个元素 a 及每个理想 $\mathfrak{a}$，元素 a 关于 $\mathfrak{a}$ 整，当且仅当 a 关于 B 中理想 $\mathfrak{a}B$ 整，该理想由 $\mathfrak{a}$ 生成。

**b)** 假设 A 是诺特约化环，记 $\mathfrak{p}_{1},\ldots,\mathfrak{p}_{r}$ 为 A 的极小素理想，并考虑自然单射：

$$
\mathrm{A} \rightarrow \prod_ {1 \leqslant i \leqslant r} \mathrm{A} / \mathfrak {p} _ {i}.
$$

证明它使 $\prod_{1\leqslant i\leqslant r}\mathrm{A} / \mathfrak{p}_i$ 成为整的 A-代数。

**c)** 由此推出，给定诺特环 A，A 的元素 a 关于理想 $\mathfrak{a}$ 整的充要条件是：对于 A 的每个极小素理想 p，a 在 A/p 中的像关于理想 $(\mathfrak{a} + p)/p$ 整。

**d)** 证明若 $\overline{a} = \overline{b}$，则理想 $a$ 和 $b$ 具有相同的极小相伴素理想。

## 解答

**a)** 此处需 $A\hookrightarrow B$ 为整扩张；若只要求任意整同态，下降为假，例如 $A=k[X]$、$B=A/(X)$、$\mathfrak a=0$、$a=X$。在单射情形，上升直接把整方程映到 $B$。反之 $P(\mathfrak aB)$ 是由 $P(\mathfrak a)$ 与次数零的 $B$ 生成的环，故整于 $P(\mathfrak a)$。若 $av$ 整于前者，传递给它整于后者，而方程的系数与 $av$ 都在 $A[v]$，由单射等式也在其中成立。习题 8 给所求下降。

**b)** 有限个商的积是有限 $A$-模，因此该代数有限且整；单射是约化性。

**c)** 先过到 $A_{\rm red}$。若 $a$ 的像满足整方程，提升系数可得其值在原环中幂零；把这个首一多项式取相应正幂，仍每个第 $i$ 系数在 $\mathfrak a^i$，且在 $a$ 上值为零，所以可重新提升整性。现假设 $A$ 约化，用 b) 的整扩张。若各分量满足整方程，可把若干方程通过乘适当的变量次幂补到同一次数，再逐系数组成有限积环上的同一个方程（理想扩张为各分量理想的积）。a) 将整性下降到 $A$。必要性总由取商。

**d)** 整于 $\mathfrak a$ 的元素模 $\mathfrak a$ 后幂零，故 $\sqrt{\overline{\mathfrak a}}=\sqrt{\mathfrak a}$。等整闭包就给等根基，从而 $A/\mathfrak a$ 与 $A/\mathfrak b$ 的极小伴随素（其支撑的极小素）相同。

---
