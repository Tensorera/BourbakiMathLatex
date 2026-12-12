## 题面

设 A 是拓扑空间 X 的一个局部闭子空间。证明 X 的这样的开子集 U 所成的集——使得 $A \subset U$ 且 A 在 U 中是闭的——有一个最大元素，即 A 相对于 $\overline{A}$ 的边界在 X 中的余集。

## 解答

局部闭等价于在自身闭包中开，故其在 $\overline A$ 中的边界为 $F=\overline A\setminus A$，它在闭子空间 $\overline A$ 中闭，故在 $X$ 中闭。对任一含 $A$ 的开集 $U$，$A$ 在 $U$ 中的闭包为 $U\cap\overline A$，所以它在 $U$ 中闭等价于 $U\cap F=\varnothing$。最大者正是 $X\setminus F$。

---
