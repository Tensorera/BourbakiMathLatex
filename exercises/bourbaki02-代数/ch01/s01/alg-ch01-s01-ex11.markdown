## 题面

设 $\top$ 是 $\mathbf{E}$ 上的一个结合律， $\mathbf{A}$ 与 $\mathbf{B}$ 是 $\mathbf{E}$ 的在该律下稳定的两个子集；证明，若 $\mathbf{B} \top \mathbf{A} \subset \mathbf{A} \top \mathbf{B}$ ，则 $\mathbf{A} \top \mathbf{B}$ 是 $\mathbf{E}$ 的稳定子集。

## 解答

给定 $A\top B$ 中的任意两个元素 $a_1\top b_1$ 和 $a_2\top b_2$，其中 $a_i\in A,b_i\in B$。由 $B\top A\subseteq A\top B$，存在 $a_3\in A,b_3\in B$ 使 $b_1\top a_2=a_3\top b_3$。利用结合律，

$$
(a_1\top b_1)\top(a_2\top b_2)
=(a_1\top a_3)\top(b_3\top b_2).
$$

$A,B$ 的稳定性使 $a_1\top a_3\in A$ 且 $b_3\top b_2\in B$，所以结果属于 $A\top B$。

---
