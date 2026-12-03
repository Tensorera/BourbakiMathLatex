## 题面

设 $(p_n)$ 是一个严格递增的素数序列，使得 $p_n$ 不整除下列数中的任何一个

$$
a + b \left(1 + p _ {1} + p _ {1} p _ {2} + \dots + p _ {1} p _ {2} \dots p _ {n - 1}\right) \quad \text { for } \quad | a | \leqslant n \quad \text { and } \quad | b | \leqslant n.
$$

在有理平面 $\mathbf{Q}^2$ 中，考虑 $\mathbf{Z}$ -模 $\mathbf{M}$ ，它由如下定义的序列 $(x_n)$ 生成：

$$
x _ {0} = (1, 0), \quad x _ {1} = (0, 1), \quad x _ {n + 1} = p _ {n} ^ {- 1} \left(x _ {0} + x _ {n}\right) \quad \text { for } \quad n \geqslant 1.
$$

证明 M 的秩为 2，并且 M 的每个秩 1 子模都是循环的（注意 $x_{0}$ 和 $x_{n}$ 构成 M 的由诸 $x_{i}$ （满足 $i \leqslant n$ ）生成的子模的一组基）。

## 解答

题面的避整除条件应施于列出的**非零**整数，否则 $a=b=0$ 已不可能。每一步避开有限集的所有素因子即可择取 $p_n$。

写 $P_n=p_1\cdots p_n,\ P_0=1$，并令 $L_n=\mathbf Z x_0+\mathbf Z x_n$。递推说明它包含此前所有生成元，$L_{n+1}/L_n$ 为阶 $p_n$ 的循环群。坐标计算给出
$$
x_n=P_{n-1}^{-1}(T_n,1),\qquad
T_n=\sum_{j=0}^{n-2}P_j
$$
（空和为零）。因此 $L_n\subseteq\mathbf Z[1/P_{n-1}]^2$，且 $x_0+x_n=P_{n-1}^{-1}(T_n+P_{n-1},1)$。取任一有理直线 $\ell=\mathbf Q(a,b)$，其中 $(a,b)$ 为整数原始向量。若 $\ell\cap L_{n+1}$ 严格包含 $\ell\cap L_n$，则有 $v\in\ell\cap L_{n+1}$，使 $p_nv\equiv c(x_0+x_n)\pmod{p_nL_n}$，其中 $c$ 模 $p_n$ 非零。将与 $(a,b)$ 的行列式模 $p_n$ 化简，得 $p_n\mid a-b(T_n+P_{n-1})$。当 $n$ 足够大，避整除条件排除此式，除非该整数等于零；而 $T_n+P_{n-1}$ 严格增加，因此等号最多发生一次（$b=0$ 时不发生）。故直线交最终稳定，成为一个循环子模。$M$ 含 $x_0,x_1$ 且包含于 $\mathbf Q^2$，所以秩为 $2$；每个秩一子模包含于相应交中，因而也是循环的。

---
