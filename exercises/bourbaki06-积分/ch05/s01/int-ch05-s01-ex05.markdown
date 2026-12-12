## 题面

设 $(\mu_n)$ 是 $T$ 上的正测度序列，拟强收敛于 $\mu$ （在 $\mathcal{M}(T)$ 中）（Ch. III, §1, 习题 8）。

**a)** 证明：若映射 $f$ （$\mathbf{T}$ 到一个拓扑空间 $\mathbf{G}$ 中的映射）是 $\mu_n$ -可测的（对每个 $n$ ），则它是 $\mu$ -可测的（利用 Ch. IV, §1 的习题 6 b)）。

**b)** 设 $\mathbf{f}$ 是 T 到一个 Banach 空间 $F$ 中的映射，它是本质 $\mu_n$ -可积的（对每个 $n$ ）。证明：若序列 $(\mu_n^\bullet (|\mathbf{f}|))$ 有界，则 $\mathbf{f}$ 是本质 $\mu$ -可积的（习题 2）。用一个例子说明不一定有 $\int \mathbf{f} d\mu = \lim_{n\to \infty}\int \mathbf{f} d\mu_n$ （对 $\mu_n$ 取紧空间上的一个点测度，使得 $\lim \| \mu_n\| = 0$ ）；但当 $\mathbf{f}$ 有界且具紧支集时，这一关系式成立。

## 解答

**(a)** 拟强收敛给出对每个紧 \(K\)，\(|\mu_n-\mu|(K)\to0\)，因为可用一个在 \(K\) 上至少为 \(1\) 的非负紧支撑连续函数控制。给定 \(K,\epsilon>0\)，选充分大的 \(n\) 使这一变差小于 \(\epsilon/2\)。由 \(f\) 对 \(\mu_n\) 可测，取紧 \(K'\subset K\) 使 \(f|_{K'}\) 连续且 \(\mu_n(K\setminus K')<\epsilon/2\)。于是
\[
 \mu(K\setminus K')\le\mu_n(K\setminus K')+|\mu_n-\mu|(K)<\epsilon.
\]
这正是 \(\mu\)-可测性。

**(b)** 由 (a)，\(\mathbf f\) 对 \(\mu\) 可测。第 2 题的下半连续性给出
\(\mu^\bullet(|\mathbf f|)\le\liminf_n\mu_n^\bullet(|\mathbf f|)<\infty\)，故依本节命题 9 本质可积。

反例取 \(T=[0,1]\)、\(F=\mathbf R\)、\(\mu_n=n^{-1}\varepsilon_{1/n}\)、\(\mu=0\)。令 \(f(1/n)=n\)，其余点取 \(0\)。测度对总变差范数趋于零，满足各项假设，但 \(\int f\,d\mu_n=1\) 而 \(\int f\,d\mu=0\)。

若 \(\mathbf f\) 有界且零于某紧 \(K\) 外，则已对 \(\mu,\mu_n\) 可测且可积。它也对 \(|\mu_n-\mu|\) 可测，因为该测度受 \(\mu_n+\mu\) 支配，而共同 Lusin 紧集可由两测度的支配与局部近似得到。具体而言，对于两测度的和，取各自 Lusin 紧集的并，其上函数连续（有限闭集粘合），且对每一测度的亏损都足够小。于是
\[
 \left|\int\mathbf f\,d\mu_n-\int\mathbf f\,d\mu\right|
 \le\|\mathbf f\|_\infty|\mu_n-\mu|(K)\to0.
\]

---
