## 题面

**第 4 题**

设 B 是整环，A 是 B 的子环。设存在 B 的 $n \geqslant 1$ 个元素 $t_{1}, \ldots, t_{n}$，它们在 A 上代数无关，且 B 在 $A[t_{1}, \ldots, t_{n}]$ 上整。设 n 是 B 的一个极大理想，$p = n \cap A$。则存在 B 的素理想 q，它含于 n、异于 n 且包含 p。（先通过考虑 A 的整闭包 $A'$（含于 B 的分式域中）与环 $B' = B[A']$，化归为 A 整闭的情形；在 A 整闭的情形，利用 §2 第 4 节定理 3。）

## 解答

令 $A'$ 为 $A$ 在 $\operatorname{Frac}B$ 中的整闭包，并置 $B'=B[A']$。则 $B'/B$ 整，取 $\mathfrak n'$ 位于 $\mathfrak n$ 上。$t_i$ 仍在 $A'$ 上代数无关，因为 $\operatorname{Frac}A'/\operatorname{Frac}A$ 代数，引入代数系数不改变这些变量的超越次数。$B'$ 整于 $A'[t_1,\ldots,t_n]$。记 $\mathfrak p'=\mathfrak n'\cap A'$，$\mathfrak N=\mathfrak n'\cap A'[t_1,\ldots,t_n]$。后者极大，且真包含素理想 $\mathfrak p'A'[t_i]$，因为商 $(A'/\mathfrak p')[t_i]$ 不是域（$n\ge1$）。

多项式环 $A'[t_i]$ 整闭，故由 §2 节 4 的下降定理，在 $\mathfrak n'$ 内取一个位于 $\mathfrak p'A'[t_i]$ 上的素理想 $\mathfrak q'\subsetneq\mathfrak n'$。由 $B'/B$ 整，同收缩素理想不可严格包含，故 $\mathfrak q=\mathfrak q'\cap B$ 真含于 $\mathfrak n$，并且包含 $\mathfrak p$。

---
