## 题面

设 K 是一个交换域，A 是形如 $\begin{pmatrix} a & b \\ 0 & c \end{pmatrix}$（其中 $a, b, c \in K$）的矩阵所成之集。验证 A 是矩阵环的一个子环，且其根由 a = c = 0 确定。证明 $\begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ 在 A/Re(A) 中的像是 A/Re(A) 中心的一个幂等元。

## 解答

两个上三角矩阵的和、积仍上三角，并且含单位矩阵，故 $A$ 为子环。取严格上三角理想
$$
J=\left\{\begin{pmatrix}0&b\\0&0\end{pmatrix}:b\in K\right\}.
$$
它平方为零，所以包含于 Jacobson 根。取对角线给出 $A/J\simeq K\times K$，该商无根，所以 Jacobson 根只能是 $J$。在商中，题示矩阵对应于 $(1,0)$，自然为中心幂等元。

---
