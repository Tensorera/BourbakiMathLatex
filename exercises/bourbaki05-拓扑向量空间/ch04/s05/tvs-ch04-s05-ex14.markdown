## 题面

设 $\mathbf{E}$ 为满足第一可数公理的 Banach 空间。元素的序列 $(e_n)_{n\geqslant 0}$ （$\mathbf{E}$ 中的）称为 Banach 基，如果下列性质成立：对每个 $x\in \mathbb{E}$ ，存在唯一的标量序列 $(a_{n})$ 使 $x = \sum_{n = 0}^{\infty}a_{n}e_{n}$ ，其中右端的级数

收敛。

**a)** 证明族 $(e_n)$ 是完全的且自由的。设 $E_n$ 为由诸 $e_m$ （指标满足 $m \leqslant n$ ）生成的 E 的（闭）向量子空间，$P_n$ 为 E 到 $E_n$ 上的由 $P_n \cdot (\sum_{m=0}^{\infty} a_m e_m) = \sum_{m=0}^{n} a_m e_m$ 定义的投影算子。证明诸 $P_n$ 是连续线性映射，且

$\sup_{n}\| P_{n}\| < + \infty .$（考虑 E 上由 $\left\| \sum_{n = 0}^{\infty}a_n e_n\right\| = \sup_{n}\left\| \sum_{m = 0}^{n}a_me_m\right\|$

证明 E 对此范数完备，并由此推出它与 E 上给定的范数等价（参见 I, p. 17, 定理 1）。）证明对每对整数 $p < q$ ，投影 $P_{q,p}$（从 $\mathrm{E}_q$ 到 $\mathrm{E}_p$ 、平行于由诸 $e_m$ （指标 $m$ 满足 $p + 1 \leqslant m \leqslant q$ ）生成的向量子空间）的范数被一个与 $p, q$ 无关的数所界定。

**b)** 反之，设 $(e_{n})$ 为 E 中元素的一个完全序列，它是一个自由族，且诸投影 $P_{q,p}$ （对 $0 \leqslant p < q$ ）的范数被一个与 p 和 q 无关的数 M 所界定。证明 $(e_{n})$ 是 E 的 Banach 基。（先证明序列 $(e_{n})$ 拓扑自由并定义诸投影算子 $P_{n}$ ；于是对所有 n 有 $\|P_{n}\| \leqslant M$ 。其次注意，若 $d(x, E_{n})$ 是点 $x \in E$ 到 $E_{n}$ 的距离，则 $\|x - P_{n} \cdot x\| \leqslant (M + 1) d(x, E_{n})$ 。) $^{1}$

$^{1}$ 显然，E 中存在 Banach 基蕴含 E 满足第一可数公理。但也存在满足第一可数公理而没有 Banach 基的 Banach 空间的例子（P. ENFLO, Acta Math., t. CXXX (1973), p. 309-317）。

## 解答

**a)** 展开的存在性使 $(e_n)$ 的线性张成稠密，唯一性使任一有限线性关系平凡。定义
$$
|x|_*=\sup_n\|P_nx\|.
$$
因部分和收敛到 $x$，有 $\|x\|\le |x|_*<\infty$，且它是范数。为证完备性，设 $(x_j)$ 对 $|\cdot|_*$ Cauchy，则 $(x_j)$ 在原范数下收敛至某个 $x$。对每个 $n$，$(P_nx_j)$ 在有限维 $E_n$ 中 Cauchy，取得极限 $y_n$。由有限维的投影连续性，$y_n$ 的基坐标与 $y_m$ 的前 $n+1$ 个一致（$m\ge n$）。因此可写 $y_n=\sum_{k=0}^n a_ke_k$。给定 $\varepsilon>0$，当 $j$ 足够大，令另一个 Cauchy 指标趋于极限得到
$$
\sup_n\|P_nx_j-y_n\|\le\varepsilon,\qquad \|x_j-x\|\le\varepsilon.
$$
固定这样的 $j$，再令 $n\to\infty$，利用 $P_nx_j\to x_j$ 可得 $y_n\to x$。故 $(a_k)$ 正是 $x$ 的唯一展开，$y_n=P_nx$，第一条估计也给出 $x_j\to x$ 对 $|\cdot|_*$ 成立。由开映射定理，两个 Banach 范数等价，所以存在 $M$ 使 $\|P_nx\|\le M\|x\|$ 对各 $n$ 成立。$P_{q,p}$ 是 $P_p$ 在 $E_q$ 上的限制，故范数也至多 $M$。

**b)** 在稠密的代数张成上令 $P_n$ 取前 $n+1$ 项。有限投影估计给出统一界 $M$（可令 $M\ge1$），故每个 $P_n$ 唯一延拓为到 $E_n$ 的连续投影。$P_n-P_{n-1}$（规定 $P_{-1}=0$）是到 $\mathbb K e_n$ 的连续坐标投影，这给出拓扑无关性。若 $y\in E_n$，则
$$
\|x-P_nx\|=\|(I-P_n)(x-y)\|\le(1+M)\|x-y\|.
$$
取下确界，得到题给估计。由于 $\bigcup_n E_n$ 稠密且递增，$d(x,E_n)\to0$，故 $P_nx\to x$。由这些投影的兼容性，$P_nx=\sum_{k\le n}a_ke_k$ 给出展开。对任何其他收敛展开应用连续坐标投影，逐项相同，故唯一。

这里并不需要另外假设现代意义的第一可数性。原版脚注所指的实质限定是可分性：基的可数线性全体族使空间可分，而可分 Banach 空间仍可能没有 Schauder 基。

---
