## 题面

**第 5 题**

给出右 A-模 E、左 A-模 F 以及 F 的两个子模 $F'$ 、 $F''$ 的一个例子，使 $E \otimes (F' \cap F'')$ 在 $E \otimes F$ 中的典范像不是 $E \otimes F'$ 与 $E \otimes F''$ 的典范像的交（参看习题 3(a)）。

## 解答

取 $A=K[X,Y]$，$F=A$，$F'=XA$、$F''=YA$，以及 $E=A/(X-Y)$。在 $E\otimes_AF=E\simeq K[X]$ 中，两支像都是 $(X)$，故交为 $(X)$。但 $F'\cap F''=XYA$，它的张量像为 $(X^2)$，严格小于 $(X)$。

---
