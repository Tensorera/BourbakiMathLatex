## 题面

设 X、Y 为两个拓扑空间，A（相应地，B）为 X（相应地，Y）的拟紧子集。证明：若 U 是 $A \times B$ 在 $X \times Y$ 中的任一邻域，则存在 X 中 A 的邻域 V 与 Y 中 B 的邻域 W，使得 $V \times W \subset U$。

## 解答

不妨 $U$ 开。固定 $a\in A$，对每个 $b\in B$ 选开矩形 $V_{a,b}\times W_{a,b}\subset U$。在 $B$ 一侧有限选取覆盖，取这些 $W$ 的并为 $W_a$，相应 $V$ 的交为 $V_a$；于是 $V_a\times W_a\subset U$ 且 $W_a$ 含 $B$。再从 $V_a$ 选有限个覆盖 $A$，其并为 $V$，相应 $W_a$ 的交为 $W$，得到 $V\times W\subset U$。空因子时取相应邻域为空即可。

---
