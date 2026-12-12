## 题面

**第 6 题**

给出整环 A 与以 A 为子环的环 B 的一个例子，使 B 是平坦 A-模，但存在既非投射又非有限生成的 A-模 E，对此 $B \otimes_{A} E$ 是有限生成的自由 B-模。

## 解答

取 $A=\mathbb Z$、$B=\mathbb Q$、$E=\mathbb Q$。$B$ 是局部化，因而平坦；$\mathbb Q\otimes_{\mathbb Z}\mathbb Q\simeq\mathbb Q$ 是秩一自由 $B$ 模。有限个有理数的整数线性组合具有共同分母，故不生成 $\mathbb Q$。而任意到自由交换群 $L$ 的同态 $E\to L$ 为零，因为其像包含于 $\bigcap_{r\ge0}2^rL=0$。投射交换群可嵌入自由交换群为直因子，故 $E$ 不投射。

---
