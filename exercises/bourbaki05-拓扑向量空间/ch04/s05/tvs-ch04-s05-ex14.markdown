## 题面

设 $\mathbf{E}$ 为满足第一可数公理的 Banach 空间。元素的序列 $(e_n)_{n\geqslant 0}$ （$\mathbf{E}$ 中的）称为 Banach 基，如果下列性质成立：对每个 $x\in \mathbb{E}$ ，存在唯一的标量序列 $(a_{n})$ 使 $x = \sum_{n = 0}^{\infty}a_{n}e_{n}$ ，其中右端的级数

收敛。

**a)** 证明族 $(e_n)$ 是完全的且自由的。设 $E_n$ 为由诸 $e_m$ （指标满足 $m \leqslant n$ ）生成的 E 的（闭）向量子空间，$P_n$ 为 E 到 $E_n$ 上的由 $P_n \cdot (\sum_{m=0}^{\infty} a_m e_m) = \sum_{m=0}^{n} a_m e_m$ 定义的投影算子。证明诸 $P_n$ 是连续线性映射，且

$\sup_{n}\| P_{n}\| < + \infty .$（考虑 E 上由 $\left\| \sum_{n = 0}^{\infty}a_n e_n\right\| = \sup_{n}\left\| \sum_{m = 0}^{n}a_me_m\right\|$

证明 E 对此范数完备，并由此推出它与 E 上给定的范数等价（参见 I, p. 17, 定理 1）。）证明对每对整数 $p < q$ ，投影 $P_{q,p}$（从 $\mathrm{E}_q$ 到 $\mathrm{E}_p$ 、平行于由诸 $e_m$ （指标 $m$ 满足 $p + 1 \leqslant m \leqslant q$ ）生成的向量子空间）的范数被一个与 $p, q$ 无关的数所界定。

**b)** 反之，设 $(e_{n})$ 为 E 中元素的一个完全序列，它是一个自由族，且诸投影 $P_{q,p}$ （对 $0 \leqslant p < q$ ）的范数被一个与 p 和 q 无关的数 M 所界定。证明 $(e_{n})$ 是 E 的 Banach 基。（先证明序列 $(e_{n})$ 拓扑自由并定义诸投影算子 $P_{n}$ ；于是对所有 n 有 $\|P_{n}\| \leqslant M$ 。其次注意，若 $d(x, E_{n})$ 是点 $x \in E$ 到 $E_{n}$ 的距离，则 $\|x - P_{n} \cdot x\| \leqslant (M + 1) d(x, E_{n})$ 。) $^{1}$

$^{1}$ 显然，E 中存在 Banach 基蕴含 E 满足第一可数公理。但也存在满足第一可数公理而没有 Banach 基的 Banach 空间的例子（P. ENFLO, Acta Math., t. CXXX (1973), p. 309-317）。

## 解答

---
