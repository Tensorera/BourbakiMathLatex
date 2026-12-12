## 题面

设 $\mathbf{E}$ 是无穷维可度量化局部凸空间。

**a)** 证明：存在 E 的点的一个趋于 0 的序列 $(a_{n})$，以及 E 的闭向量子空间的一个递减序列 $(\mathbf{L}_n)$，使 $\mathbf{L}_n$ 在 E 中的余维数为 $n$，且对所有 $n$，点 $a_{n}$ 属于 $\mathbf{L}_n - \mathbf{L}_{n + 1}$。

**b)** 进一步假设 E 完备。证明：此时可以找到满足条件 a) 的序列 $(a_{n})$ 与 $(\mathrm{L}_{n})$，使此外对实数的每个有界序列 $(\lambda_{n})$，通项为 $\lambda_{n}a_{n}$ 的级数在 E 中交换收敛，且线性映射 $(\xi_{n})\mapsto\sum_{n}\xi_{n}a_{n}$（Banach 空间 $\mathcal{B}(\mathbf{N})$ 到 E 中的）是单射且连续的。

**c)** 由 b) 推出：当 E 是无穷维 Fréchet 空间时，E 在 R 上的每个基的基数至少等于 $2^{\mathrm{Card}(\mathbf{N})}$（参见 I, 第 22 页, 习题 5）。

若存在一个在 $\mathbf{E}$ 中稠密的可数集，则 $\mathbf{E}$ 的每个基都具有连续统的基数。

## 解答

**a)** 取定义拓扑的半范数序列 $(p_j)_{j\ge0}$。令 $L_0=E$。构造到 $L_n$ 后，因其余维有限而仍无穷维，取连续线性型 $\ell_n$ 在 $L_n$ 上非零（局部凸 Hausdorff 性和 Hahn–Banach）；令 $L_{n+1}=L_n\cap\ker\ell_n$。它闭，余维恰增一。取 $a_n\in L_n$ 使 $\ell_n(a_n)\ne0$，并缩放到 $p_j(a_n)\le2^{-n}$ 对所有 $j\le n$。则 $a_n\to0$。

**b)** 对每个固定 $p_j$，$\sum_n p_j(a_n)<\infty$，所以若 $\lambda=(\lambda_n)$ 有界，所有有限子和组成 Cauchy 网，完备性保证其收敛（也就不依赖次序）。映射 $T(\lambda)=\sum_n\lambda_n a_n$ 线性，且
$$
p_j(T\lambda)\le\|\lambda\|_\infty\sum_n p_j(a_n),
$$
故连续。若 $\lambda\ne0$，令 $n$ 是首个非零系数的指标。所有后续 $a_m$ 在 $L_{n+1}$，从而被 $\ell_n$ 消去，故 $\ell_n(T\lambda)=\lambda_n\ell_n(a_n)\ne0$，得单射。

**c)** 在 $\ell^\infty$ 中，向量 $(1,t,t^2,\dots)$（$0<t<1$）构成连续统大小的线性无关族，任有限组由 Vandermonde 行列式可检验。由 b) 得 Hamel 维数下界。若 $E$ 有可数稠密集，则它是第二可数度量空间，每点由含它的基开集所确定，所以基数至多连续统。Hamel 维数因此恰为连续统。

---
