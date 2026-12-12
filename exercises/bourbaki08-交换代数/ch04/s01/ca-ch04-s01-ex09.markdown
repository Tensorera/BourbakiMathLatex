## 题面

**第 9 题**

设 A 是 Noether 环，a 是 A 的理想。

**(a)** 要使 A 的理想 b 满足 a: b ≠ a，必须且只需 b 含于某个素理想 p ∈ Ass(A/a)。

**(b)** 设 A 是域 K 上 3 个未定元的多项式代数 K[X, Y, Z]。设 n = AX，m = AX + AY + AZ，a = n ∩ m²。证明存在包含 a 的素理想 p 使 a: p ≠ a，但它不伴随于 A。

## 解答

**(a)** $(\mathfrak a:\mathfrak b)/\mathfrak a$ 是 $A/\mathfrak a$ 中被 $\mathfrak b$ 消去的子模。若它非零，由 Noether 性有某个伴随素理想，自动伴随于 $A/\mathfrak a$，且含 $\mathfrak b$。反向若 $\mathfrak b\subseteq\mathfrak p=\operatorname{Ann}(x+\mathfrak a)$，则该非零元素在上述子模内，故冒号理想严格较大。

**(b)** $X\notin\mathfrak a$，但 $\mathfrak m X\subseteq (X)\cap\mathfrak m^2=\mathfrak a$。故 $\mathfrak m$ 正是 $X+\mathfrak a$ 的零化子（它极大且零化子为真），且 $\mathfrak a:\mathfrak m\ne\mathfrak a$。$A$ 整，故其正则模唯一的伴随素理想为 $0$，不含此极大理想。

---
