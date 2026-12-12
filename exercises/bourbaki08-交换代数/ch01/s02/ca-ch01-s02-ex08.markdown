## 题面

**第 8 题**

设 C 是交换环，E、F 是两个 C-模。证明 $\lambda(E \otimes_{\mathbb{C}} F) \geqslant \inf(\lambda(E), \lambda(F))$ 。

## 解答

所给不等式一般不成立，英文本也是这一表述。取域扩张 $K/k$，使 $[K:k]=\infty$，并取整环 $A=k+xK[x]$。选 $t\in K\setminus k$，令 $E=A/xA$、$F=A/(tx)A$。因为 $x,tx$ 非零，各模都有长度一的有限自由解消（左端核为零），所以 $\lambda(E)=\lambda(F)=+\infty$。但
$$
E\otimes_AF=A/(xA+txA),\qquad xA\cap txA=x^2K[x].
$$
第二式由比较 $x$ 次项系数得出：两边的一次项系数只能分别在 $k$、$kt$ 中，故交中均为零。$x^2K[x]/x^3K[x]$ 为无限维 $k$-空间，且 $A$ 作用经 $A/xK[x]=k$，所以 $x^2K[x]$ 不有限生成。$xA$、$txA$ 均为秩一自由模，由第 6 题 (f)，和 $xA+txA$ 不有限表示，再由第 6 题 (b) 的核比较，$A/(xA+txA)$ 无有限 $2$-表示。它有显然的有限 $1$-表示，故其 $\lambda$ 恰为 $1$。

---
