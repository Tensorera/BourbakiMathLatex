## 题面

**第 5 题**

令 A 为整闭环，分式域为 K。给定 A 的素理想 p 以及 K 的元素 x，满足 $x \notin A_{p}$ 且 $x^{-1} \notin A_{p}$，则 A[ x] 的理想 pA[x] 是素理想；有：pA[x] ∩ A = p，且典范同态 (A/p)[X] → A[x]/pA[x] 是同构。

## 解答

第 4 题 a) 的论证只用 $A$ 整闭，不用它局部，故评价 $A[X]\to A[x]$ 的核仍由线性关系生成。若 $aX+b$ 为其中的关系而 $a\notin\mathfrak p$，则 $x=-b/a\in A_{\mathfrak p}$，矛盾。若 $b\notin\mathfrak p$，则 $x^{-1}=-a/b\in A_{\mathfrak p}$，也矛盾。所以所有关系的系数均在 $\mathfrak p$，整个核在 $\mathfrak p A[X]$ 中。取模后给出典范同构
\[
(A/\mathfrak p)[X]\simeq A[x]/\mathfrak p A[x].
\]
右端因而是整环，且 $A/\mathfrak p$ 在其中单射，这分别给出素性及收缩等式。

---
