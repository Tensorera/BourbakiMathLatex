## 题面

设 X 与 Y 是集合 E 的任意两个子集，令 $X \top Y = X \cup Y$ 若 $X \cap Y = \varnothing$ ，令 $X \top Y = E$ 若 $X \cap Y \neq \varnothing$ ；证明这样在 $\mathfrak{P}(E)$ 上定义的合成律是结合的且交换的。

## 解答

定义式对 $X,Y$ 对称，故律是交换的。并且 $E$ 是吸收元。对任意 $U\subseteq E$，若 $U\ne\varnothing$，则 $E\cap U\ne\varnothing$，故 $E\top U=E$。若 $U=\varnothing$，则 $E\top U=E\cup U=E$。

若 $X,Y,Z$ 两两不交，两种结合的值都是 $X\cup Y\cup Z$。否则，对于任一种加括号的写法，先合成的两集合若有交，则第一次合成得到 $E$，第二次仍得到 $E$。若先合成的两集合没有交，第三个集合一定与其中至少一个有交，所以第一次所得的并集与第三个集合有交，第二次同样得到 $E$。故律是结合的。

---
