## 题面

设 A 为交换环，$n \geqslant 1$ 为整数。对于系数在 A 中的矩阵 $M = (m_{i,j})$（其型为 $(n, n)$），我们把 M 的积和式称为元素

$$
\mathrm{per(M)} = \sum_ {\sigma \in \mathrm{S} _ {n}} m _ {1, \sigma (1)} \dots m _ {n, \sigma (n)}
$$

该元素属于 A。

设 $k \geqslant 1$ 为整数。用 $X_{n,k}$ 表示由实系数的、型为 $(n, n)$ 且每列恰含 k 个等于 1 的系数（其余系数全为零）的矩阵 M 所成的集合。

证明极限

$$
\lim _ {n \to + \infty} \left(\inf _ {\mathrm{M} \in \mathrm{X} _ {n, k}} \operatorname{per} (\mathrm{M})\right) ^ {1 / n}
$$

存在。

## 解答

对每个 $n>k$，取每一列都在相同的前 $k$ 行为 1，其余为 0。因为至少有一行全零，任一置换项为零，积和式为零。其余候选矩阵积和式非负，所以给定下确界从 $n>k$ 起恒为零，所求极限为零。

---
