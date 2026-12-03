## 题面

¶ 设 A 是一个环。A 的左底座（或简称底座）s 是 A-模 $A_{s}$ 的底座，即（VIII, 第 65 页）A 的极小左理想之和。它是一个半单 A-模，而它的同型分量称为它的足。设 a 是 s 的一个足。

a) 证明 $\mathfrak{a}$ 是一个双边理想，并且含于 $\mathfrak{a}$ 的诸平方为零的极小理想（习题 7）之和是一个双边理想，即 $\mathfrak{a}$ 与其零化子之交。

b) 设 a 包含一个平方非零的极小理想。证明不存在 a 的非零元素 x 满足 ax = 0（利用习题 7, c)）。

c) 在 b) 的假设下，证明伪环 a（I, §8, No. 1, 第 98 页）的每个左理想都是 A 的理想（注意 a 的极小理想就是 A 的含于 a 的极小理想）。

d) 设 A 的底座 s 不包含任何平方为零的极小左理想。证明 A 的每个作为 A-模具有有限长度的左理想 b 都含于 $\mathfrak{s}$（对 $\mathfrak{b}$ 的长度用归纳法，注意若 $e$ 是 $\mathfrak{b}$ 中的幂等元，则 $\mathfrak{be}$ 是 $\mathfrak{b}$ 的一个直因子）。

## 解答

**a)** 每个右乘都保持单左子模的同构类型或将其送为零，所以同型分量 $\mathfrak a$ 双边。其左零化子 $\{x:x\mathfrak a=0\}$ 也双边。对单左理想 $L\subset\mathfrak a$，若 $L^2=0$，习题 7 c) 给出 $LS=0$ 对每个同型单子模 $S$ 成立，所以 $L\mathfrak a=0$；反向由包含立即成立。利用半单模的子模是单子模之和，得所述和恰为 $\mathfrak a\cap\{x:x\mathfrak a=0\}$。

**b)** 取 $L^2\ne0$ 的极小左理想 $L\subset\mathfrak a$，则对每个同型单子模 $S$ 有 $LS=S$。于是对 $x\in\mathfrak a$，分解半单模 $Ax$ 可得 $\mathfrak a(Ax)=Ax$。因 $\mathfrak a$ 双边，又有 $\mathfrak a(Ax)=\mathfrak a x$。故 $\mathfrak a x=0$ 蕴含 $x=0$。

**c)** 若 $J$ 是 $\mathfrak a$ 的左理想，则 $x\in J$ 时 $Ax=\mathfrak a x\subset J$，故 $J$ 也是 $A$ 的左理想。题面最后的“理想”须读作左理想，而非双边理想（如 $\mathfrak a=A=\mathbf M_2(K)$ 就有真非零左理想）。

**d)** 若 $\mathfrak b\ne0$，取其中的极小左理想，由假设及习题 7 可写为 $Ae$，其中 $e$ 为非零幂等元。右乘 $e$ 给出 $\mathfrak b\to Ae$ 的投影，因为像含 $e$ 且包含于 $Ae$。其核是长度更小的左理想，由归纳含于 $\mathfrak s$，故 $\mathfrak b\subset\mathfrak s$。

---
