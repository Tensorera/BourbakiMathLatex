## 题面

**第 31 题**

设 A 是一个诺特整环，$\overline{A}$ 是 A 在其分式域的一个有限扩张中的整闭包。如果 A 的维数至多为 2，则 $\overline{A}$ 是诺特环。（使用第 79 页习题 7、第 81 页习题 14 以及 Krull-Akizuki 定理（参见 VII，§ 2，第 5 号）。）

## 解答

记 $D=\overline A$，由习题 14，$D$ 为 Krull 环。取 $D$ 的任一高度 $1$ 素理想 $P$，令 $p=P\cap A$。必有 $p\ne0$，因为 $A\setminus0$ 上的 $D$ 的局部化为域。故 $\dim(A/p)\le1$，且由习题 11 a)，$\operatorname{Frac}(D/P)=\kappa(P)$ 在 $\operatorname{Frac}(A/p)$ 上有限。若 $\dim(A/p)=0$，$D/P$ 是有限扩张域；若为 $1$，Krull–Akizuki 定理适用于 Noether 一维整环 $A/p$ 及其中间环 $D/P$，得 $D/P$ 为 Noether。于是 $D$ 的每个高度 $1$ 素商均 Noether，由习题 7，$D$ Noether。

---
