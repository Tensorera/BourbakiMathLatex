## 题面

**第 3 题**

证明：若 A 是 Jacobson 环，则 A[[X]] 不是 Jacobson 环。（比较 Specmax(A) 与 Specmax(A[[X]])。）

## 解答

对任意 $f\in A[[X]]$，$1-Xf$ 的常数项为 $1$，因而可逆，故 $X$ 属于 $A[[X]]$ 的 Jacobson 根。所有极大理想于是来自 $A[[X]]/(X)\simeq A$，即 $\mathfrak m A[[X]]+(X)$，其中 $\mathfrak m$ 为 $A$ 的极大理想；这里也可理解为常数项落在 $\mathfrak m$ 中的全部级数。若 $A\ne0$，$X$ 却不幂零。因此零理想的根不同于包含它的所有极大理想的交，$A[[X]]$ 不是 Jacobson 环。这一论证对所有非零 $A$ 成立；若约定允许零环，须把它从叙述中排除。

---
