## 题面

**第 2 题**

设 $k$ 为域，A 为一个本质有限型 $k$-代数，B 为一个 $k$-代数，$p$ 为整数。

**a)** 若 A 与 B 都满足性质 $S_{p}$（§ 1, 习题 8），则 $A \otimes_{k} B$ 亦然（按命题 4 的证明方式论证，并利用该处 f)）。

**b)** 设 K 为 k 的一个扩张；为使 $\mathrm{A}_{(\mathbb{K})}$ 满足 $S_{p}$，必须且只需 A 满足之。

## 解答

对任意有限生成域扩张 $L/k$ 和任意扩域 $F/k$，$L\otimes_k F$ 是局部完全交，故 Macaulay。证明时先取 $L/k$ 的超越基，此纯超越扩张给 $F$ 上多项式环的局部化。随后把有限代数扩张分成有限个单生成扩张，每步由一个首一多项式取商。该多项式在前一步的多项式环上是非零因子，所以保持局部 Macaulay 性，分层即结论。

**a)** $A\otimes_k B$ 对 $A$ 平坦且 Noether（$A$ 本质有限型，且这里按 $(S_p)$ 的定义 $B$ 为 Noether）。其在 $\mathfrak q$ 的纤维为 $\kappa(\mathfrak q)\otimes_k B$。从 $B$ 看，这一纤维是平坦扩张，各纤维为两个域的张量，且 $\kappa(\mathfrak q)$ 本质有限生成，故上述论证给各纤维 Macaulay。两次用 §1 习题 8(f) 的平坦上升规则，得到结论。

**b)** $A\to A\otimes_k K$ 忠实平坦，在 $\mathfrak q$ 的纤维为 $\kappa(\mathfrak q)\otimes_k K$，是刚证的 Macaulay 环。用同一习题的上升、下降规则即双向成立。

---
