## 题面

**第 16 题**

在环 A 中，设 p 是非极大的素理想，q 是异于 p 的 p-准素理想。设 x 是 p - q 的元素，y 是 A - p 的元素且 $p + Ay \neq A$ 。证明理想 $a = q + Axy$ （它满足 $p \supset a \supset q$ ）不是准素的（注意 $x \in a$ 是不可能的）。

## 解答

若 $x\in\mathfrak q+Axy$，则 $(1-a y)x\in\mathfrak q$ 对某个 $a$ 成立。$y$ 在 $A/\mathfrak p$ 中非单位，故 $1-a y\notin\mathfrak p$。它在准素商 $A/\mathfrak q$ 上乘法单射，迫使 $x\in\mathfrak q$，矛盾。因此 $x\notin\mathfrak a$。又 $\sqrt{\mathfrak a}=\mathfrak p$ 由 $\mathfrak q\subseteq\mathfrak a\subseteq\mathfrak p$。$y$ 不在这个根中却零化非零类 $x+\mathfrak a$，所以 $\mathfrak a$ 不准素。

---
