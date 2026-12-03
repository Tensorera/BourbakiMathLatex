## 题面

设 $\mathbf{K}$ 是含 $q$ 个元素的有限域，并且

$$
\mathrm{P} (\mathbf {X}) = a _ {0} + a _ {1} \mathbf {X} + \dots + a _ {q - 2} \mathbf {X} ^ {q - 2}
$$

K[X] 中次数为 q - 2 的一个多项式。设 r 为矩阵

$$
A = \left( \begin{array}{c c c c} a _ {0} & a _ {1} & \dots & a _ {q - 2} \\ a _ {1} & a _ {2} & \dots & a _ {0} \\ \dots & \dots & \dots & \dots \\ a _ {q - 2} & a _ {0} & \dots & a _ {q - 3} \end{array} \right).
$$

证明 P 在 K 中的、异于 0 的不同根的个数是 q - 1 - r。（考虑乘积 VA，其中 V 是元素 $x_{1}, x_{2}, \ldots, x_{q-1}$ （属于 $K^{*}$ ）的范德蒙德矩阵。）

## 解答

这里 $r$ 是矩阵 $A$ 的秩。令 $m=q-1$，以 $0,\ldots,m-1$ 编号行列，则 $A_{ij}=a_{i+j\bmod m}$。令 $V$ 的 $x$ 行为 $(1,x,\ldots,x^{m-1})$，其中 $x$ 遍历 $K^\times$。由于 $x^m=1$，
$$
(VA)_{x,j}=\sum_i x^i a_{i+j\bmod m}
=x^{-j}P(x).
$$
所以 $VA=D V'$，其中 $D$ 对角元是 $P(x)$，$V'$ 是各 $x^{-1}$ 的 Vandermonde 矩阵。$V,V'$ 均可逆，因此 $r$ 恰为非零 $P(x)$ 的个数，所求即 $m-r$。

---
