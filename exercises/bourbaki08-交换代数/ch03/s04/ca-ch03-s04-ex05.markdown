## 题面

**第 5 题** ¶

设 A 为 Hensel 局部环，B 为有限生成 A-模的（不必交换的）A-代数，b 为 B 的双边理想，令 $\overline{\mathbf{B}} = \mathbf{B} / \mathfrak{b}$。

**(a)** 证明 $\varepsilon$ 中的每个幂等元 $\overline{\mathbf{B}}$ 都是 $\mathbf{B}$ 中某个幂等元的典范像（考虑由单个元素生成的 $\mathbf{B}$ 的子代数，将其化约到交换情形）。

**(b)** 令 $(\varepsilon_{n})_{n\geqslant 1}$ 为 $\overline{\mathbf{B}}$ 中元素的无限序列，使得

$$
\varepsilon_ {i} \varepsilon_ {j} = \delta_ {i j} \varepsilon_ {j}
$$

对于每个指标有序对 $(i,j)$。证明 B 中存在幂等元的正交序列 $(e_n)_{n\geq 1}$，使得 $\varepsilon_{n}$ 都是 $e_n$ 的典范像，对所有 $n$。（仿照代数，第 VIII 章，第 6 节，习题 10 作归纳；注意若 $e,e^{\prime}$ 是 B 的两个满足 $ee^{\prime} = 0$ 的幂等元，则 $e^{\prime} - e^{\prime}e = e''$ 是满足 $ee'' = e''e = 0$ 的幂等元。）

**(c)** 现在假设 b 是 B 的 Jacobson 根。令 n 为一个整数，$(\varepsilon_{ij})$（$1 \leqslant i \leqslant n, 1 \leqslant j \leqslant n$）为 $\overline{B}$ 中的元素族，满足 $\varepsilon_{ij}\varepsilon_{hk} = \delta_{jh}\varepsilon_{ik}$ 且 $1 = \sum_{i=1}^{n} \varepsilon_{ii}$。证明 B 中存在元素族 $(e_{ij})$（$1 \leqslant i \leqslant n, 1 \leqslant j \leqslant n$），满足 $e_{ij}e_{hk} = \delta_{jh}e_{ik}$ 且 $1 = \sum_{i=1}^{n} e_{ii}$，并且对于每个指标有序对，$\varepsilon_{ij}$ 是 $e_{ij}$ 的典范像。（使用 (b)、代数第 VIII 章第 6 节的习题 11 以及代数第 VIII 章第 1 节的习题 9。）推出若 $\overline{B}$ 同构于矩阵环 $\mathbf{M}_{r}(\overline{\mathbf{D}})$，其中 $\overline{D}$ 是不必交换的域，则 B 同构于矩阵环 $\mathbf{M}_{r}(\mathbf{D})$，其中 D 是有限生成 A-模的 A-代数，且其 Jacobson 根 $\mathfrak{d}$ 满足 $D/\mathfrak{d}$ 同构于 $\overline{D}$（参见代数，第 VIII 章，第 1 节，习题 9 和 3）。证明若进一步 B 是 A 上的 Azumaya 代数（第二章，第 5 节，习题 14），则 D 也是。~

## 解答

---
