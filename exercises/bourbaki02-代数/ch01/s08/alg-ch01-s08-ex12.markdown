## 题面

设 A 为一个环，且 $(\mathfrak{a}_{i})_{i\in I}$ 为 A 的左理想的有限族，使得 A 的加法群是诸加法群 $a_{i}$ 的直和。若 $1=\sum_{i\in I}e_{i}(e_{i}\in\mathfrak{a}_{i})$ ，则 $e_{i}^{2}=e_{i}, e_{i}e_{j}=0$ （若 $i\neq j$）且 $a_{i}=Ae_{i}$ （对所有 $x\in A$ 写出 x=x.1）。反之，如果 $(e_{i})_{i\in I}$ 是 A 的幂等元的有限族，满足 $e_{i}e_{j}=0$ （对 $i\neq j$）且 $1=\sum_{i}e_{i}$ ，则 A 是诸左理想 $Ae_{i}$ 的直和。为使诸理想 $Ae_{i}$ 是双边的，必要且充分条件是诸 $e_{i}$ 属于 A 的中心。

## 解答

因 $Ae_i\subseteq\mathfrak a_i$，分解 $x=x1=\sum_i xe_i$ 是 $x$ 在给定直和中的坐标展开。若 $x\in\mathfrak a_j$，由唯一性可知 $xe_j=x$，而 $xe_i=0$ 对 $i\ne j$。取 $x=e_j$ 得所求幂等性与正交性。并且所有 $x\in\mathfrak a_j$ 都有 $x=xe_j$，故 $\mathfrak a_j=Ae_j$。

反向，若各 $e_i$ 幂等、两两正交且和为 $1$，每个 $x$ 可由 $x=\sum_i xe_i$ 分解。若 $\sum_i x_i=0$ 且 $x_i\in Ae_i$，右乘 $e_j$ 得 $x_j=0$，所以分解是直和。

若各 $e_i$ 在中心，$(a e_i)b=(ab)e_i$，故 $Ae_i$ 都是双边理想。反之，若各 $Ae_i$ 均是双边理想，则 $e_i x\in Ae_i$ 对每个 $x$ 成立。由坐标展开的结论得 $(e_i x)e_i=e_i x$，且 $(e_j x)e_i=0$ 对 $j\ne i$ 成立。因此
$$
x e_i=\sum_j (e_j x)e_i=e_i x,
$$
故各 $e_i$ 均在中心。

---
