## 题面

**第 8 题**

设 A 是一个环，B 是一个 A-代数（不必交换），E 是一个有限生成左 B-模。

**(a)** 设 S 是 A 的一个乘性子集，并给 $S^{-1}B = S^{-1}A \otimes_{A} B$ 赋以它的 $S^{-1}A$ -代数结构；于是可以把 $S^{-1}E$ 视为一个左 $S^{-1}B$ -模（《代数》第 VIII 章 § 7 第 1 节），它同构于 $S^{-1}B \otimes_{B} E$ 。证明：若 E 是平坦 B-模，则 $S^{-1}E$ 是平坦 $S^{-1}B$ -模。

**(b)** 设 $(\mathbf{S}_{\lambda})_{\lambda \in L}$ 是 A 的乘性子集的一个族，使得对 A 的每个极大理想 m，存在 $\lambda \in L$ 满足 $m \cap S_{\lambda} = \varnothing$ 。证明 $\bigoplus_{\lambda \in L} S_{\lambda}^{-1} B$ 是一个忠实平坦 B-模（左模或右模；参看 § 2 习题 8）。证明：若对所有 $\lambda \in L$ ，$S_{\lambda}^{-1} E$ 是平坦（相应地，忠实平坦）$S_{\lambda}^{-1} B$ -模，则 E 是平坦（相应地，忠实平坦）B-模（利用第 I 章 § 3 习题 9，取 $C_{\lambda} = S_{\lambda}^{-1} A$ ）。

**(c)** 假设诸 $S_{\lambda}$ 满足条件 (b)，且 L 有限。证明：若对每个 $\lambda \in L$ ，$S_{\lambda}^{-1}E$ 是有限生成投射 $S_{\lambda}^{-1}B$ -模，则 E 是有限生成投射 B-模。

## 解答

**(a)** 中央基变换的张量结合律给出
$$
(S^{-1}A\otimes_A B)\otimes_B E\simeq S^{-1}A\otimes_A E.
$$
对任意右 $S^{-1}B$-模 $X$，$X\otimes_{S^{-1}B}S^{-1}E\simeq X\otimes_B E$。限制标量保持单射，所以 $E$ 平坦即推出 $S^{-1}E$ 平坦。

**(b)** 对任意左或右 $B$-模 $X$，用 $\bigoplus_\lambda S_\lambda^{-1}B$ 张量，作为 $A$-模得到 $\bigoplus_\lambda S_\lambda^{-1}X$。该操作由 §2 练习 8 正合且检验非零，故直和在两侧忠实平坦。对右 $B$-模的单射 $X\to Y$，局部化后与 $S_\lambda^{-1}E$ 张量仍单射，而且自然等同于先与 $E$ 张量再局部化。由忠实平坦检验，$X\otimes_B E\to Y\otimes_B E$ 单射，故 $E$ 平坦。若各 $S_\lambda^{-1}E$ 还忠实平坦，对 $X\ne0$ 有某个 $S_\lambda^{-1}X\ne0$，因而 $(X\otimes_B E)$ 有一个非零局部化，故本身非零，得忠实性。

**(c)** 取有限秩自由模 $F$ 满射到 $E$，核为 $K$。每个局部化后此满射分裂，故 $S_\lambda^{-1}K$ 是有限秩自由模的直因子，有限生成。对每个 $\lambda$，从 $K$ 选有限多个元素，局部化后生成该项（清去各自的分母）。因 $L$ 有限，这些元素合成一个有限生成子模 $K_0\subseteq K$，而 $K/K_0$ 的全部局部化为零，故 $K=K_0$。因此 $E$ 有限表示。有限表示保证 $\operatorname{Hom}_B(E,-)$ 与这些中央局部化交换（从有限自由表示取核）。于是 $\operatorname{id}_E$ 在各局部化中属于 $\operatorname{Hom}_B(E,F)\to\operatorname{Hom}_B(E,E)$ 的像。用第 7 题的成员判准得它在原像中，即 $F\to E$ 有截面，故 $E$ 有限生成投射。

---
