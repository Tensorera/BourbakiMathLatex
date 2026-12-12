## 题面

设 $a_{ij}$ （ $1 \leqslant i \leqslant n$ ， $1 \leqslant j \leqslant n$ ）是一些 $\geqslant 0$ 的数，使得对每个指标 $i$ 有 $\sum_{j=1}^{n} a_{ij} = 1$ ，且对每个指标 $j$ 有 $\sum_{i=1}^{n} a_{ij} = 1$ 。设 $x_i$ （ $1 \leqslant i \leqslant n$ ）是 $n$ 个数

$$
> 0;
$$

$$
y _ {i} = a _ {i 1} x _ {1} + a _ {i 2} x _ {2} + \dots + a _ {i n} x _ {n} \quad (1 \leqslant i \leqslant n).
$$

试证 $y_{1}y_{2}\ldots y_{n}\geqslant x_{1}x_{2}\ldots x_{n}$ （对每个指标 i 估计 $\log y_{i}$ 的下界）。

## 解答

对数为凹函数，且第 $i$ 行的权重和为 $1$，故 $\log y_i\ge\sum_j a_{ij}\log x_j$。对 $i$ 求和后利用各列的权重和也为 $1$，得到 $\sum_i\log y_i\ge\sum_j\log x_j$。取指数即得。

---
