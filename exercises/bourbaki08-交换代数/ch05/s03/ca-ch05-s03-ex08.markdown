## 题面

**第 8 题**

设 A 是环。为使 A 是 Jacobson 环，必须且只需：对每个极大理想 $m'$（多项式环 A[X] 的），$m' \cap A$ 都是 A 的极大理想。（注意：若整环 B 有 Jacobson 根 $R \neq 0$，且 $b \in R$，$b \neq 0$，则 B 与 B[X] 的包含 $1 + bX$ 的一个极大理想之交不能包含 b。）

## 解答

若 $A$ 为 Jacobson 环，则有限型代数的极大理想收缩为极大理想（§4 定理 3），应用于 $A[X]$。

反过来，假设题列收缩性质，对任一素理想 $\mathfrak p$，商 $R=A/\mathfrak p$ 也有同样性质，因为 $R[X]$ 是对应的多项式商。若 $R$ 的 Jacobson 根含 $0\ne b$，则 $1+bX$ 在整环 $R[X]$ 中不是单位，故属于某个极大理想 $\mathfrak M$。收缩 $\mathfrak M\cap R$ 不能包含 $b$，否则 $1\in\mathfrak M$；而它由假设为 $R$ 的极大理想，必须包含 $b$，矛盾。因此 $R$ 的 Jacobson 根为零。对每个 $\mathfrak p$ 都如此，即每个素理想是其上方极大理想的交，所以 $A$ 为 Jacobson 环。

---
