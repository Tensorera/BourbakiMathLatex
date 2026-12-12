## 题面

**第 9 题**

令 A 为整环，B 为包含 A 且整于 A 的整环。令 p 为 A 的素理想，并假设分式环 $A_{p}$ 的整闭包是局部环。对 B 中位于 p 之上的每个素理想 q，都有 ht(q) = ht(p)（使用 V, § 2, n° 1, 命题 2）。

## 解答

先以 $A_{\mathfrak p}$ 及 $B'=(A\setminus\mathfrak p)^{-1}B$ 替换 $A,B$，并把 $\mathfrak q$ 替换为其延拓；这两个局部化均保留各指定素理想以下的素链。现在 $A$ 是局部环，极大理想为 $\mathfrak p$。设 $C$ 是 $A$ 在其分式域的整闭包，$D$ 是它在 $\operatorname{Frac}(B')$ 的整闭包。$D$ 整于 $B'$，故取其上位于 $\mathfrak q B'$ 的素理想 $Q$。$Q\cap C$ 位于 $\mathfrak p$ 之上，因整扩张必为极大理想，而 $C$ 局部，故是其唯一极大理想 $\mathfrak n$。由整扩张保存维数，$\operatorname{ht}\mathfrak n=\dim C=\dim A=\operatorname{ht}\mathfrak p$。

$C$ 是整闭域而 $D$ 整于 $C$，由降链定理可将 $\mathfrak n$ 以下的任意有限素链提升到 $Q$ 以下。收缩到 $B'$ 后，这些项仍各异（因为 $D$ 整于 $B'$，素理想不可比性），给出 $\operatorname{ht}\mathfrak q\ge\operatorname{ht}\mathfrak p$。反向把 $\mathfrak q$ 下的链收缩到 $A$，用 $B'$ 整于 $A$ 的不可比性。两者合起来即等式，也适用于无穷高度。

---
