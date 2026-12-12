## 题面

**第 8 题**

设 A 为滤过环，$(\mathbf{A}_{n})$ 为其滤过，E 为滤过 A-模，$(\mathbf{E}_{n})$ 为其滤过。证明若 $A_{0} = A$ 且 $E_{0} = E$，则从 $(a, x) \mapsto ax$ 到 E 的映射 $A \times E$ 关于由这些滤过定义的拓扑是一致连续的。

## 解答

若 $a-b\in A_n$ 与 $x-y\in E_n$，则
$$
ax-by=(a-b)x+b(x-y)\in A_nE_0+A_0E_n\subseteq E_n .
$$
所需的输入差的邻域 $A_n\times E_n$ 只依赖于输出的零邻域 $E_n$，故关于滤过所定的平移一致结构一致连续。

---
