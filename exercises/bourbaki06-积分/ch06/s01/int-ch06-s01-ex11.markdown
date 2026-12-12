## 题面

设 $\mu$ 是 $T = [0,1]$ 上的 Lebesgue 测度，$F$ 是具有可数标准正交基 $(\mathbf{e}_n)$ 的 Hilbert 空间。设 $\mathbf{f}$ 是 $T$ 到 $F$ 中的映射，满足 $\mathbf{f}(0) = 0$，且 $\mathbf{f}(t) = 2^n \mathbf{e}_n / n$ 在区间 $[2^{-n-1}, 2^{-n}]$ 上成立（$n \geqslant 0$）。试证 $\mathbf{f}$ 是 $\mu$-可测的、标量 $\mu$-可积的，且 $\int \mathbf{f} d\mu \in F$，但 $\int^* |\mathbf{f}| d\mu = +\infty$。

## 解答

题中 $n=0$ 时分母为零，相邻区间也共用端点。取 $n\ge1$，将区间半开化，在剩下的区间与零点取零；任意有限的端点值也不影响积分。所得函数具有可数个值，每个值的原像可测；在紧集中取有限多个原像的紧子集可近乎覆盖，故满足 Lusin 可测性。对 $z$ 的坐标 $z_n$，
$$
\int|\langle f,z\rangle|\,d\mu=\sum_{n\ge1}\frac{|z_n|}{2n}
 \le \|z\|_2\Big(\sum_{n\ge1}(2n)^{-2}\Big)^{1/2}.
$$
积分由 Hilbert 空间中的向量 $\sum_{n\ge1}e_n/(2n)$ 表示，而 $\int^*\|f\|\,d\mu=\sum_{n\ge1}(2n)^{-1}=\infty$。

---
