## 题面

假设 $k$ 是一个体，$A$ 是一个无限维 $k$-代数，并且 $A$ 的每个真左理想都在 $k$ 上有限维。

a) 证明我们有 $Aa = 0$ 对每个左理想 $a \neq A$ 成立（考虑同态 $\gamma : A \to \operatorname{End}_{k}(a)$）。

b) 设 $\mathfrak{r}$ 是 A 的极大左理想之和。证明 $\mathfrak{r}$ 异于 A（利用习题 9），$\mathfrak{r}$ 是一个双边理想，且 $A / \mathfrak{r}$ 是一个体（参见习题 7）。c) 设 $u$ 是模 $\mathfrak{r}$ 的一个（左或右）单位元。证明我们有 $\mathfrak{ru} = \mathfrak{r}$（注意我们有 $Au = A$）。

c) 证明 rA 为零（考虑 r 在 A 中的右零化子，并按 a) 的方式推理），然后证明 r 为零。由此得出 A 是一个体。

## 解答

a) 对真左理想 $I$，作用映射 $A\to\operatorname{End}_k(I)$ 的核是左理想且余维有限（$I$ 有限维）。因 $A$ 无限维，该核亦无限维，必须等于 $A$，故 $AI=0$。

b) 所有真左理想都在 $L=\{x:Ax=0\}$ 中。若 $L=A$，乘法为零，任一无限维真子空间都是左理想，矛盾。所以 $L$ 真，且它是一个左理想，必为唯一极大者，$\mathfrak r=L$。它是双边理想，因 $Ax=0$ 蕴含 $A(xa)=0$。商的唯一左理想为零和全体。$A$ 为 Artin（任何严格下降链第一步已落入有限维空间），若商没有非零乘积则 $A^3=0$（$A\mathfrak r=0$），由修正后的习题 9 矛盾。故这个商以左正则给忠实单伪模，无根，习题 7 给有单位元，再由左理想条件可知为体。

c) 取商的单位元提升 $u$，$Au$ 是左理想且映满商，所以 $Au=A$（所有真左理想都在 $\mathfrak r$ 中）。对 $x\in\mathfrak r$ 写 $x=au$，则模 $\mathfrak r$ 后 $a$ 的像为零，故 $\mathfrak r u=\mathfrak r$。

最后，右作用 $A\to\operatorname{End}_k(\mathfrak r)$ 是反同态，核为双边理想、余维有限，因无限维必须等于 $A$。于是 $\mathfrak r A=0$，由 $\mathfrak r u=\mathfrak r$ 得 $\mathfrak r=0$。

---
