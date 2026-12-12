## 题面

**第 15 题**

**(a)** 若 A 是 Prüfer 整环，则对于 A 的每个素理想 p，A/p 也是 Prüfer 整环。

**(b)** 若 A 是 Prüfer 整环，则对于 A 的每个不含 0 的乘法子集 S，$S^{-1}A$ 也是 Prüfer 整环。

**(c)** 设 K 是一个域，$(\mathbf{A}_{\lambda})$ 是 K 的子环组成的一个非空右有向族。证明：若各个 $A_{\lambda}$ 都是 Prüfer 整环，则它们的并 A 也是 Prüfer 整环（使用习题 12 (ζ)）。

## 解答

**(a)** $A/\mathfrak p$ 的任一极大理想处的局部环形如 $A_{\mathfrak m}/\mathfrak p A_{\mathfrak m}$。赋值环模素理想所得整环仍为赋值环，因为任意两个主理想的比较关系可下降到这个商。故由习题 12 的局部判据得结论。

**(b)** $S^{-1}A$ 在任一素理想处的局部环就是 $A$ 在对应素理想处的局部环，为赋值环，结论同样由局部判据得到。

**(c)** 设 $F=\operatorname{Frac}A$，任给 $0\ne x\in F$，其分子、分母同在某个 $A_\lambda$，所以 $x\in\operatorname{Frac}A_\lambda$。用习题 12 $(\zeta)$ 在该层求出 $y$，以及表示 $y\in A_\lambda$、$y\in xA_\lambda$ 和 $y-1\in(1-x)A_\lambda$ 的系数。包含到 $A$ 后这些同余仍成立。于是 $A$ 也满足 $(\zeta)$，故 Prüfer。

---
