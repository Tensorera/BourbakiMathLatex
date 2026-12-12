## 题面

考察与区间 [0, 1] 相同的局部紧空间 T、T'，以及 T 与 T' 上分别与 Lebesgue 测度相同的测度 $\mu, \mu'$。设 F 是一个 Hilbert 空间，具有可数标准正交基，并将其排成双重序列 $(\mathbf{e}_{mn})$；设 F' = F 为其对偶。令 $\mathbf{u}_m(t) = \mathbf{e}_{mn}$，适用于 $(n-1)2^{-m} \leqslant t < n2^{-m}$ 与 $1 \leqslant n \leqslant 2^m$；令 $\mathbf{f}(t, t') = 2^m \mathbf{u}_m(t)$，适用于 $2^{-m} < t' \leqslant 2^{-m+1}$，最后令 $\mathbf{f}(t, 0) = 0$ 与 $\mathbf{f}(1, t') = 0$。试证 $\mathbf{f}$ 关于乘积测度 $\mu \otimes \mu'$ 是标量可积的，但函数 $t' \mapsto \mathbf{f}(t, t')$ 不是标量 $\mu'$-可积的——对任何 $t \in T$ 都是如此。

## 解答

令 $I_{mn}=[(n-1)2^{-m},n2^{-m})$，$J_m=(2^{-m},2^{-m+1}]$。对任一对偶向量，记它在基上的系数为 $a_{mn}$，则 $\sum_{m,n}|a_{mn}|^2<\infty$。标量化可测，而且其绝对积分为
$$
\sum_m2^{-m}\sum_{n\le2^m}|a_{mn}|
\le \sum_m 2^{-m/2}\Big(\sum_{n\le2^m}|a_{mn}|^2\Big)^{1/2}<\infty,
$$
两次使用 Cauchy–Schwarz 即得。固定 $t<1$，以 $n(m)$ 表示满足 $t\in I_{m,n(m)}$ 的编号。取对偶向量 $a_{m,n(m)}=1/m$、其余坐标为零。它平方可和，但切片的标量绝对积分为 $\sum_m1/m=\infty$。题面指定 $f(1,t')=0$，故 $t=1$ 的切片可积。结论适用于每个 $0\le t<1$。

---
