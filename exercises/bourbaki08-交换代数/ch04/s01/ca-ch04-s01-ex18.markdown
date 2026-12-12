## 题面

**第 18 题**

设 A 是环，M 是 A-模。要使元素 $c \in A$ 满足：对每个 $a \in A$ （其位似映射 $a_{M}$ 为单射），$b_{M}$ 对所有形如 $a + \lambda c$ （其中 $\lambda \in A$ ）的 b 都是单射位似映射，只需 c 属于 $\operatorname{Ass}_{f}(M)$ 的极大元之交（用习题 17 (b)）。这个条件必要吗？

## 解答

设 $\Sigma=\operatorname{Ass}_f(M)$。若 $\Sigma$ 的每个成员都包含在某个极大成员中，则由第 17 题 (b)，当 $a_M$ 单射而 $c$ 属各极大成员的交时，$a+\lambda c$ 不可能落入任何极大成员，故也不落入任何 $\mathfrak p\in\Sigma$，所求倍乘皆单射。有限 $\Sigma$ 时该覆盖条件自动成立。

一般环上原充分性缺这个条件。取 $A=k[X_1,X_2,\ldots]$、$\mathfrak p_n=(X_1,\ldots,X_n)$、$M=\bigoplus_{n\ge1}A/\mathfrak p_n$。任一非零元素的有限多个分量的零化子之交，是严格上升链中最小的那一个，故 $\Sigma=\{\mathfrak p_n:n\ge1\}$ 无极大成员，极大成员之交按空交为 $A$。但 $a=c=1,\lambda=-1$ 使结论失败。

即使覆盖条件满足，该条件也不总是必要。令 $A=k[X,Y]_{(X,Y)}$，取所有高一素理想 $\mathfrak p$ 对应的 $A/\mathfrak p$ 的直和。$\Sigma$ 恰是这些高一素（有限支撑元素的零化子是其中有限交），彼此不可比。由唯一分解，每个非零非单位都在某个高一素，故单射倍乘恰由单位给出。取 $c=X$，对任一单位 $a$，$a+\lambda X$ 仍为单位，但 $X\notin(Y)$，所以并不在所求交中。

---
