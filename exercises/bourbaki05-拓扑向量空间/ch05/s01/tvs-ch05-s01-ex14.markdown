## 题面

设 E 是无穷维 Banach 空间。a) 证明：对每个整数 N，存在由 E 中 N 个范数为 1 的向量组成的序列 $(b_{j})_{1 \leqslant j \leqslant N}$，使得对每个由 N 个标量组成的序列 $(\xi_{j})_{1 \leqslant j \leqslant N}$，我们有

$$
\left\| \sum_ {j = 1} ^ {\mathrm{N}} \xi_ {j} b _ {j} \right\| ^ {2} \leqslant 4 \sum_ {j = 1} ^ {\mathrm{N}} | \xi_ {j} | ^ {2}
$$

（利用习题 12, b)）。

**b)** 对每个数列 $(\lambda_n)_{n\geqslant 1}$（由数 $\geqslant 0$ 组成，满足 $\sum_{n}\lambda_{n}^{2} < +\infty$），证明：存在一个由 E 的点组成的序列 $(x_{n})_{n\geqslant 1}$，使得 $\| x_n\| = \lambda_n$（对所有 $n$），且级数 $(x_{n})$ 可和。（利用习题 13, a) 的 a)。）

**c)** 由 b) 推出：在每个无穷维 Banach 空间中，都存在一个交换收敛但不绝对收敛的级数（Dvoretzky-Rogers 定理）。

## 解答

**a)** 在足够高维的有限维实子空间应用习题 12 b)，取 $N$ 个 Hilbert 正交单位向量 $a_j$。其原范数至少 $3/4$，而 $\|\cdot\|\le|\cdot|_2$。令 $b_j=a_j/\|a_j\|$，对实标量有 $\|\sum t_j b_j\|\le(4/3)(\sum |t_j|^2)^{1/2}$。若 $E$ 是复 Banach 空间，在其底实空间这样选择，再将任意复系数拆成实部与虚部，三角不等式和 Cauchy–Schwarz 给常数 $(4/3)\sqrt2\le2$。所得平方界即题式。

**b)** 以连续有限块划分正整数，使第 $j$ 块中 $\lambda_n^2$ 的和至多 $4^{-j}$（首块可单独较大）。可递归选取分割端点，使每次剩余尾量足够小。对每块选择 a) 的向量，置 $x_n=\lambda_n b_n$。该块的任意有限子和范数至多 $2(\sum_{\rm 块}\lambda_n^2)^{1/2}$。这些界对块可和，因此整个族满足有限子和的尾部 Cauchy 判据，且每项有指定范数。

**c)** 例如 $\lambda_n=1/n$ 平方可和而不可和，代入 b) 即得。

---
