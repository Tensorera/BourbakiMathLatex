## 题面

设 E 是一个实 Hilbert 空间，具有一个标准正交基 $(x_{n})_{n\in \mathbf{N}}$。设 T 是赋以弱化拓扑的空间 E，并设 $(a_{n})_{n\in \mathbf{N}}$ 是一列实数，使得 $0 < a_{n} < 1$（对所有 $n$），且 $\lim_{n\to \infty}n^2\log a_n = 0$。对每个 $n\in \mathbf{N}$，置 $\mu_{n} = \sum_{p\in \mathbf{N}}a_{n}^{p}(1 - a_{n})\cdot \varepsilon_{n\cdot x_{p}}$。证明 $\mu_{n}$ 对每个 $n \in \mathbf{N}$ 都是 T 上总质量为 1 的有界正测度，$\lim_{n\to\infty}\mu_{n}=\varepsilon_{0}$（紧收敛），并且 $\lim_{n\to\infty}\mu_{n}(\mathrm{K})=0$（对 T 的每个紧子集 $\mathrm{K}$）（对 0 的邻域组成的集合 $\mathfrak{U}$（形如 $\{x \mid (a \mid x) \leqslant 1\}$，其中 a 取遍 E）应用上一习题的判别法）。特别地，序列 $(\mu_{n})_{n \in \mathbf{N}}$ 的元素所成的集合是 $\mathcal{M}_{+}^{b}(\mathbf{T})$ 中一个相对紧子集，但它不满足 Prokhorov 条件。

## 解答

按本书 $\mathbb N$ 从 0 开始，总质量为 $(1-a_n)\sum_{p\ge0}a_n^p=1$。这是可数 Dirac 概率的和，且每个有限质量可由有限个原子逼近，故是本章意义下的有界正测度。

固定 $a\in E$，记 $U_a=\{x:(a\mid x)\le1\}$。弱拓扑的 0 邻域滤子由这类集合生成。Bessel 不等式给出
\[
\#\{p:(a\mid nx_p)>1\}\le n^2\|a\|^2.
\]
每个原子的质量至多 $1-a_n$，故
$\mu_n(T\setminus U_a)\le n^2\|a\|^2(1-a_n)\to0$，因为 $0\le1-a_n\le-\log a_n$。由习题 4，$\mu_n$ 紧收敛到 $\delta_0$。

任一弱紧集 $K$ 有范数上界：对每个 $a\in E$，$x\mapsto(a\mid x)$ 在 $K$ 上有界，应用一致有界原理于 $x\in K$ 对应的连续线性泛函。$\mu_n$ 的全部原子范数都是 $n$，故充分大 $n$ 时 $\mu_n(K)=0$。带极限加入的一列在任意拓扑空间中紧，因此序列的元素集合相对紧，而刚证性质违反 Prokhorov 的统一紧性条件。

---
