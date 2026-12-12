## 题面

设 E 是无穷维希尔伯特空间，并设 p, q 是两个整数 $\geqslant 1$；令 $p' = \left[\frac{p}{2}\right]$，$q' = \left[\frac{q}{2}\right]$（整数部分）。证明双线性映射 $(u, v) \mapsto u \wedge v$（从 $\hat{\Lambda}^{p}(\mathrm{E}) \times \hat{\Lambda}^{q}(\mathrm{E})$ 到 $\hat{\Lambda}^{p+q}(\mathrm{E})$ 中）的范数至少等于 $\left(\frac{(p' + q')!}{p'! q'!}\right)^{1/2}$。（当 $p = 2p'$ 与 $q = 2q'$ 都是偶数时，考虑 E 中一个 2n 维子空间 $E_{n}$，带标准正交基 $(e_{j})_{1 \leqslant j \leqslant 2n}$；令 $e_{j}' = e_{2j-1} \wedge e_{2j}$（对 $1 \leqslant j \leqslant n$）；考虑乘积 $u \wedge v$，其中 $u = \sum_{H} e_{H}'$，$v = \sum_{\mathbf{K}} e_{\mathbf{K}}'$，这里 H（相应地 K）取遍所有由 $p'$（相应地 $q'$）个元素组成的 $\{1, 2, ..., n\}$ 的子集所成的集，而 $e_{\mathrm{H}}' = e_{i_1}' \wedge ... \wedge e_{i_{p'}}'$（相应地 $e_{\mathbf{K}}' = e_{j_1}' \wedge ... \wedge e_{j_{q'}}'$），若 $i_1 < \cdots < i_{p'}$（相应地 $j_1 < \cdots < j_{q'}$）是 H（相应地 K）的元素的递增序列。由此推出：$\boldsymbol{\Lambda}(\mathrm{E})$ 中的乘法不能连续地延拓到 $\hat{\boldsymbol{\Lambda}}(\mathrm{E})$。）

## 解答

置 $r=p'$、$s=q'$。先取偶数次数，在按题给的正交二向量 $e_i'$ 生成的外幂中，$e_H'$ 及 $e_K'$ 分别构成正交单位族，故 $\|u\|^2=\binom nr$、$\|v\|^2=\binom ns$。两个偶次数的块换位不变号；有重复指标时乘积零，各固定的大小 $r+s$ 的并集恰出现 $\binom{r+s}{r}$ 次，所有符号均为正。故平方范数比为
$$
\frac{\|u\wedge v\|^2}{\|u\|^2\|v\|^2}
=\binom{r+s}{r}^{\!2}\frac{\binom n{r+s}}{\binom nr\binom ns}
\longrightarrow\binom{r+s}{r}.
$$
对奇数次数给相应因子另楔乘一个新的单位基向量，两个新方向彼此正交且与原方向正交。输入范数保持，乘积仅整体变号并同样保持范数，故得到相同下界。取 $r=s\to\infty$ 下界无穷大，从而外代数乘法不可能连续延拓到总 Hilbert 直和。

---
