## 题面

设 X、Y 为两个连通空间，A（相应地，B）为 X（相应地，Y）的异于 X（相应地，Y）的子集。证明：在积空间 $X \times Y$ 中，$A \times B$ 的余集是连通的。

## 解答

取 $x_0\in X\setminus A,y_0\in Y\setminus B$，由交点 $(x_0,y_0)$ 知横线 $X\times\{y_0\}$ 与竖线 $\{x_0\}\times Y$ 的并连通。补集可写为 $(X\setminus A)\times Y\ \cup\ X\times(Y\setminus B)$；它是添加各条允许的竖线和横线所得，而每条都连通且与上述连通并相交。故补集连通。

---
