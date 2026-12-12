## 题面

设 $\mathbf{F}$ 是直和空间 $\mathbf{R}^{(\mathbf{N})}$，$\mathbf{G}$ 是空间 $\ell^1 (\mathbf{N})$ (I, 第 4 页, 例)；$\mathbf{F}$ 与 $\mathbf{G}$ 通过双线性型

$$
(x, y) \mapsto \sum_ {n} \xi_ {n} \eta_ {n}
$$

置于对偶中，其中 $x = (\xi_n)\in \mathbf{F}$，$y = (\eta_{n})\in \mathbf{G}$。

**a)** 证明：在 F 中，每个凸且对于 $\sigma(F, G)$ 紧的集 K 都是有限维的。（假设相反；设 $(n_k)$ 是一个严格递增的整数序列 $>0$，$(a_k)$ 是 K 的点的序列，使得 $a_k$ 的指标 $>n_k$ 的分量均为零，但指标 $n_k$ 的分量 $\neq 0$。证明存在一个序列 $(t_k)$（其中的数 $>0$），使得 $\sum_{k} t_k < +\infty$，并且在由实数的所有有界序列组成的 Banach 空间 $\mathcal{B}(N)$ 中，

点 $\sum_{k} t_k a_k$ 的指标 $n_i$ 的分量对所有的 $i$ 都非零；由此推出部分和序列

$s_{p} = \sum_{k=1}^{p} t_k a_k$ 在 F 中对于 $\sigma(F, G)$ 不可能有极限点。

**b)** 证明：在 F 中存在对于 $\sigma(\mathrm{F},\mathrm{G})$ 的无穷维紧集（注意 G 是 F 对于由赋范空间 $\mathcal{B}(\mathbf{N})$ 的拓扑所诱导的拓扑的对偶）。证明在 F 中存在对于 $\sigma(\mathrm{F},\mathrm{G})$ 的预紧集，它们不是相对紧的。

**c)** 由 a) 与 b) 推出 $\tau(\mathbf{G},\mathbf{F})=\sigma(\mathbf{G},\mathbf{F})$，但 $\tau(\mathbf{G},\mathbf{F})$ 不同于在 F 的对于 $\sigma(\mathbf{F},\mathbf{G})$ 紧的子集上的一致收敛拓扑。

## 解答

**(a)** 平移后可设 $0\in K$。每个 $a\in K$ 在 $\ell^1$ 上给出范数为 $\|a\|_\infty$ 的线性型。因 $K$ 弱紧，这族线性型逐点有界，由一致有界原理有 $\sup_{a\in K}\|a\|_\infty=M<\infty$。若 $K$ 不含于任何有限维子空间，可按题意取 $a_k,n_k$。令 $t_1>0$，逐次取足够小的 $t_k>0$，使 $t_k\le2^{-k}$ 且对每个 $i<k$ 有
$$
Mt_k<2^{-(k-i+1)}\,|t_i a_i(n_i)|.
$$
于是 $s=\sum t_k a_k$ 在 $\ell^\infty$ 中收敛；在坐标 $n_i$ 上，较早的项均为零，较晚的项绝对值之和小于 $|t_i a_i(n_i)|/2$。故 $s$ 有无限多个非零坐标。部分和 $s_p$ 属于 $K$，因为 $\sum t_k\le1$（不足权重给 $0$）。其弱聚点必须逐坐标等于 $s$，而 $s\notin F$，与紧性冲突。

**(b)** 标准基 $e_n$ 对每个 $y\in\ell^1$ 的配对为 $y_n\to0$，所以 $\{0,e_1,e_2,\ldots\}$ 是无限维弱紧集。取 $s_p=\sum_{k\le p}2^{-k}e_k$，它在 $\ell^\infty$ 范数下是 Cauchy 列，因而 $\{s_p\}$ 预紧于弱拓扑。它的坐标极限有无限支集，任何弱聚点都必须等于这个极限，故不相对紧。

**(c)** Mackey 拓扑 $\tau(G,F)$ 由 $F$ 中绝对凸弱紧集上的一致收敛定义。由 (a) 这些集都在有限维空间内，且在该有限维拓扑下有界；故相应半范数均弱连续。反向有 $\sigma(G,F)\le\tau(G,F)$，所以相等。若允许所有弱紧集，(b) 的基向量紧集给半范数 $y\mapsto\sup_n|y_n|$，它不是由有限个配对控制的弱连续半范数，故得到严格更细的拓扑。

---
