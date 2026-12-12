## 题面

**第 5 题**

设 I 为 N 的有限子集。

**a)** 构造一个正则局部环 B 与一个 B-模 N，使得满足 $H_{\mathrm{B}}^{p}(\mathrm{N}) \neq 0$ 的整数 p 所成的集合等于 I（考虑直和）。

**b)** 构造一个局部环 A，使得满足 $\mathrm{H}_{\mathrm{A}}^{p}(\mathrm{A}) \neq 0$ 的整数 p 所成的集合等于 I（取 $A = B \oplus N$，其中 N 是平方为零的理想，并利用习题 3）。

## 解答

**a)** 若 $I$ 为空，取 $N=0$。否则记 $s=\max I$，取 $B=k[[x_1,\ldots,x_s]]$，并对 $p\in I$ 置 $N_p=B/(x_{p+1},\ldots,x_s)$。该模 Cohen–Macaulay，维数和深度都是 $p$，故其局部上同调集中于 $p$ 次，并由习题 4 知该项非零。令 $N=\bigoplus_{p\in I}N_p$ 即可。

**b)** 若 $I\ne\varnothing$，令 $A=B\ltimes N$。这是有限于 $B$ 的 Noether 局部环。其极大理想为 $\mathfrak m_B\oplus N$，$\mathfrak m_B A$ 是定义理想，因为商中的 $N/\mathfrak m_BN$ 平方为零。由习题 3(a) 并对此处的 $B$-模直和取上同调，
$$
H_A^p(A)\simeq H_B^p(B)\oplus H_B^p(N).
$$
$B$ 的唯一非零次数 $s$ 已属于 $I$，所以结果恰为 $I$。若 $I=\varnothing$，在非零 Noether 局部环中无解，因为习题 4 保证环自身的最高局部上同调非零。

---
