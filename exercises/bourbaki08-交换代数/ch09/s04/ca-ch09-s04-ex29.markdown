## 题面

**第 29 题**

设 A 是整闭的 Nagata 环，x 是 A 的分式域中不属于 A 的元素。设 B 是环 A[x]，且 a、b 是 A 的两个非零元素，满足 bx = a。

**a)** 环 $\mathbf{B}\left[\frac{1}{b}\right]$ 是整闭的。

**b)** 对于 B 的每个极大理想 m，$B_{m}$ 的整闭包是有限 $B_{m}$-代数。（使用前一个习题。）

**c)** B 的整闭包是有限 B-代数。（使用习题 26。）

## 解答

**a)** 由 $x=a/b$ 可见 $B[1/b]=A[1/b]$，故整闭。

**b)** 令 $\mathfrak n=\mathfrak m\cap A$。用 $A_{\mathfrak n}$ 作基环不改变 $B_{\mathfrak m}$，且此基环仍整闭、Noether、Nagata。若 $x\in A_{\mathfrak n}$，则 $B_{\mathfrak m}=A_{\mathfrak n}$；否则所用极大理想在 $A_{\mathfrak n}$ 的极大理想之上，满足习题 28 的修正条件。由该题 e)，$B_{\mathfrak m}$ 的整闭包有限。

**c)** $B$ 是 Noether 整环。用 a) 的正规局部化及 b) 的局部有限性，直接应用习题 26。

---
