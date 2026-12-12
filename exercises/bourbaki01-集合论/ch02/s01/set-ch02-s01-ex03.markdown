## 题面

设 A 和 B 是集合 X 的两个子集。证明关系 $B \subset GB$ 等价于 $A \subset GB$ 并且关系 $GB \subset A$ 等价于 $CA \subset B$ .

## 解答

记 $C_X D=X\setminus D$。英文原版第一式左边是 $B\subset C_X A$。按这一读法，$B\subset C_X A$ 和 $A\subset C_X B$ 都等价于 $A\cap B=\varnothing$。题面的 $B\subset C_X B$ 一般不等价于 $A\subset C_X B$，例如取 $B=X\ne\varnothing$、$A=\varnothing$，前者假而后者真。

对于第二式，取 $X$ 中的补集是反序的对合，所以 $C_X B\subset A$ 等价于 $C_X A\subset C_X(C_X B)=B$。也即两个条件均等价于 $A\cup B=X$。

---
