## 题面

**第 8 题**

设 $(a_{ij})$ 是一个有 $n$ 行 $n$ 列的实对称矩阵。

**a)** 置 $s_k = \sum_{i=1}^{n} a_{ik}$。则对所有 $\xi_1, \ldots, \xi_n \in \mathbf{R}$，

$$
\sum_ {i, k} a _ {i k} \xi_ {i} \xi_ {k} = \sum_ {k} s _ {k} \xi_ {k} ^ {2} - \frac {1}{2} \sum_ {i, k} a _ {i k} (\xi_ {i} - \xi_ {k}) ^ {2}.
$$

**b)** 设 $\zeta_1, \ldots, \zeta_n \in \mathbf{R}^*$。置 $\sum_{i} \zeta_i a_{ik} = t_k$。则

$$
\sum_ {i, k} a _ {i k} \xi_ {i} \xi_ {k} = \sum_ {k} \frac {t _ {k} \xi_ {k} ^ {2}}{\zeta_ {k}} - \frac {1}{2} \sum_ {i, k} \zeta_ {i} \zeta_ {k} a _ {i k} \left(\frac {\xi_ {i}}{\zeta_ {i}} - \frac {\xi_ {k}}{\zeta_ {k}}\right) ^ {2}.
$$

（在 $a$ ) 中，把 $\xi_{i}$ 换成 $\frac{\xi_i}{\zeta_i}$，把 $a_{ik}$ 换成 $\zeta_i\zeta_k a_{ik}$。）

**c)** 若存在数 $\zeta_1, \ldots, \zeta_n > 0$ 使得 $\sum_{i} \zeta_i a_{ik} = 0$（$k = 1, 2, \ldots, n$），且 $a_{ij} \leqslant 0$（对 $i \neq j$），则二次型 $\sum_{i,k} a_{ik} \xi_i \xi_k$ 是退化且正的。（利用 b)。）

**d)** 设 $\sum_{i,j} q_{ij} \xi_i \xi_j$ 是 $\mathbf{R}^n$ 上一个二次型，满足 $q_{ij} \leqslant 0$（对 $i \neq j$）。假设不存在分割 $\mathrm{I} \cup \mathrm{J}$（$\{1,2,\ldots,n\}$ 的分割）使得 $q_{ij} = 0$（对 $i \in \mathrm{I}, j \in \mathrm{J}$）。则该二次型非退化且正当且仅当存在 $\zeta_1 > 0, \ldots, \zeta_n > 0$ 使得 $\sum_{j} \zeta_i q_{ik} = 0 (k = 1, \ldots, n)$。

## 解答

---
