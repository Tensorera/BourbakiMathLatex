## 题面

设 X 为局部紧空间 T 的局部紧子空间。证明：对 T 上的每个测度 $\lambda$，测度 $\lambda_{X}$ 的支集是测度 $\varphi_{X} \cdot \lambda$ 的支集在 X 上的迹。

## 解答

对正测度，设 $\eta=\mathbf1_X\lambda=j_*\lambda_X$。对每个开集 $U\subset T$，由开集的内正则性和 §7 的诱导测度积分公式，
\[
\eta(U)=\lambda_X(U\cap X).
\]
例如，右端可由支集含于 $U\cap X$ 的紧支集函数 $0\le f\le1$ 的积分递增逼近。每个这类 $f$ 都可在 $X$ 上由一个支集含于 $U$ 的 $T$ 上的函数 $0\le h\le1$ 控制，因为 $\operatorname{supp}f$ 在 $U$ 中紧。反向不等式由把 $T$ 上的这类 $h$ 限制到 $X$ 得到。对 $x\in X$，$U\cap X$ 遍历 $x$ 在 $X$ 中的开邻域，因此两种支集的判据相同。一般测度对全变差应用这一结论即可，因为 $|\lambda_X|=|\lambda|_X$，$|\mathbf1_X\lambda|=\mathbf1_X|\lambda|$。

---
