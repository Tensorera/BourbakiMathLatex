## 题面

**第 13 题** ¶

(a) 在 Prüfer 整环 A 中，设 $a$、$b$ 是两个有限生成理想；证明：若 $b \notin a$，则存在有限生成理想 $c$，使得 $a \subset c$、$a \neq c$ 且 $bc \subset a$（考虑理想 $a + b$）。

**(b)** 由 (a) 推出：若 a 是 Prüfer 整环 A 中的有限生成理想，则在环 A/a 中，每个不是零因子的元素都是可逆的。特别地，如果素理想是极大理想，则 A 的素理想不可能是有限生成的。

**(c)** 证明在 Prüfer 整环 A 中，两个互不包含于对方的素理想 p、p' 互素（对 A 的每个极大理想 m，考虑理想 $pA_{m} + p'A_{m}$）。

**(d)** 在 Prüfer 整环 A 中，设 $\mathfrak{a}$ 是一个有限生成理想。要使 $\mathfrak{a}$ 成为本原理想（第四章，§ 2，习题 33），必要且充分条件是 $\mathfrak{a}$ 只包含于 A 的一个极大理想中（使用 (b)）；此时 $\mathfrak{a}$ 是不可约且拟素的（第四章，§ 2，习题 34），所以对于有限生成理想，这三个概念彼此等价。要使 $\mathfrak{a}$ 成为准素理想，必要且充分条件是它只包含于一个素理想（必为极大理想）$\mathfrak{m}$ 中；要使 $\mathfrak{a}$ 成为强准素理想（第四章，§ 2，习题 27），必要且充分条件还包括 $\mathfrak{mA}_{\mathfrak{m}}$ 是主理想。

## 解答

**(a)** 原结论需要 $\mathfrak a\ne0$ 且 $\mathfrak a+\mathfrak b\ne A$。例如在 $\mathbb Z$ 中取 $\mathfrak a=(2)$、$\mathfrak b=(3)$，若 $\mathfrak b\mathfrak c\subseteq\mathfrak a$，则 $\mathfrak c\subseteq\mathfrak a$。同样 $\mathfrak a=0$ 时，非零 $\mathfrak b$ 不可能与非零理想相乘为零。

在所需修正下令 $I=\mathfrak a+\mathfrak b$，并取 $\mathfrak c=\mathfrak a I^{-1}$。$I$ 及 $\mathfrak a$ 可逆，故 $\mathfrak c$ 有限生成，且由 $\mathfrak a\subset I\subset A$ 有 $\mathfrak a\subseteq\mathfrak c\subseteq A$。若等于 $\mathfrak a$，消去 $\mathfrak a$ 得 $I^{-1}=A$，矛盾。由于 $\mathfrak b\subseteq I$，还有 $\mathfrak b\mathfrak c\subseteq\mathfrak a$。

**(b)** 设 $\mathfrak a\ne0$ 为有限生成真理想。商环中的非零非单位 $\bar x$ 满足 $x\notin\mathfrak a$、$\mathfrak a+Ax\ne A$，所以对 $\mathfrak b=Ax$ 应用 (a)，有 $y\in\mathfrak c\setminus\mathfrak a$ 使 $xy\in\mathfrak a$。故 $\bar x$ 是零因子，于是非零因子必可逆。特别地，若非零素理想有限生成，其商为域，所以它必极大。题面的最后一句方向应如此修正，极大理想可以有限生成，例如 $\mathbb Z$ 中的 $(2)$。若 $\mathfrak a=0$，一般的非域 Prüfer 环也不满足所述商环结论。

**(c)** 若 $\mathfrak p+\mathfrak p'\ne A$，二者同含于某极大理想 $\mathfrak m$。但在赋值环 $A_{\mathfrak m}$ 中二者的扩张可比，收缩回 $A$ 仍可比，矛盾。因此和为 $A$。

**(d)** 设 $\mathfrak a$ 为非零有限生成真理想。按 (b)，$A/\mathfrak a$ 的零因子恰为非单位。因此零因子构成理想（第 IV 章 §2 习题 33 的 primal 性质），恰等价于 $A/\mathfrak a$ 局部，即 $\mathfrak a$ 仅在一个极大理想 $\mathfrak m$ 中。此时 $\mathfrak a A_{\mathfrak m}\cap A=\mathfrak a$，因为 $\mathfrak m$ 外的元模 $\mathfrak a$ 已可逆。若 $I\cap J\subseteq\mathfrak a$，在 $A_{\mathfrak m}$ 中两者可比，故一项包含于 $\mathfrak a A_{\mathfrak m}$，收缩后即包含于 $\mathfrak a$。这给出拟素性，因而也给出不可约性。反向不可约理想是 primal（第 IV 章所引习题），所以三者等价。

若 $\mathfrak a$ 准素，商环的零因子恰为其幂零根；由 (b)，非单位因而都是幂零元，故仅有一个素理想。反过来，若某 $\mathfrak m$ 是唯一含 $\mathfrak a$ 的素理想，商环唯一极大理想是幂零根，因而每个零因子都是幂零，$\mathfrak a$ 准素。

在这个情形，强准素性是存在 $n$ 使 $\mathfrak m^n\subseteq\mathfrak a$。若 $\mathfrak m A_{\mathfrak m}=(\pi)$ 主，准素性给出某个 $\pi^n\in\mathfrak a A_{\mathfrak m}$，收缩即得。反向若 $\mathfrak m A_{\mathfrak m}$ 非主，则其值群的正锥没有最小元，任意正值均能拆为两个严格正值，因此该最大理想等于其平方。强准素性会迫使 $\mathfrak a A_{\mathfrak m}=\mathfrak m A_{\mathfrak m}$，但前者有限生成、在赋值环中为主，矛盾。零理想须单独看待：例如在非局部整环中它仍 primal，而不只含在一个极大理想中。

---
