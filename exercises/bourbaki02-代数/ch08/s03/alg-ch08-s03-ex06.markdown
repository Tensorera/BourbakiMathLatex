## 题面

设 M 是一个 A-模，使得对 M 中每个 $x \neq 0$，模 Ax 都是单模。证明：或者 M 是单模，或者位似环 $A_{M}$ 是体（若 M 不是单模，考虑 M 的两个非零元素 x、y，使得 $y \notin Ax$，并考虑 $x + y$ 的零化子）。

## 解答

设 $M\ne0$ 且不简单。取 $x,y\ne0$ 使 $y\notin Ax$，则两个简单子模 $Ax,Ay$ 的交为零。由此
$$
\operatorname{Ann}(x+y)=\operatorname{Ann}(x)\cap\operatorname{Ann}(y).
$$
三者均为极大左理想，故相等。对任意非零 $z$，若 $z\notin Ax$，可用 $x,z$ 作相同比较；若 $z\in Ax$，则用 $z,y$。所以所有非零元素有同一左零化子 $I$，它恰是整个 $M$ 的零化子，因而是双边理想。$A_M=A/I$ 的左正则模简单，故是体。此处须排除零模，否则 $A_M=0$，而零模也不简单。

---
