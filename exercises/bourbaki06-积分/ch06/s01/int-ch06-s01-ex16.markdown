## 题面

设 $\mathbf{F}$ 是 Banach 空间，$\mathbf{F}'$ 是其对偶。对每个 $p$，当 $1 \leqslant p \leqslant +\infty$ 时，用 $\Lambda_{\mathbf{F}'}^p(\mathrm{T},\mu)$（或简记为 $\Lambda_{\mathbf{F}'}^p$）表示由这样的映射 $\mathbf{f}$——即 $\mathrm{T}$ 到 $\mathbf{F}'$ 中的、使得对每个 $\mathbf{z} \in \mathbf{F}$ 数值函数 $\langle \mathbf{z},\mathbf{f}\rangle$ 属于 $\mathcal{L}^p(\mathrm{T},\mu)$ 的映射——组成的集。有 $\Lambda_{\mathbf{F}'}^p \supset \mathcal{L}_{\mathbf{F}'}^p$，且 $\Lambda_{\mathbf{F}'}^1$ 是标量本质 $\mu$-可积的、取值于 $\mathbf{F}'$ 的函数组成的空间（$\mathbf{F}'$ 赋以 $\sigma(\mathbf{F}',\mathbf{F})$）。已知，若用 $\theta(\mathbf{z})$ 表示 $\langle \mathbf{z},\mathbf{f}\rangle$ 在 $\mathrm{L}^p(\mu)$ 中的类，则映射 $\mathbf{z} \mapsto \theta(\mathbf{z})$ 是连续的（第 4 号，引理 2）；设 $M_p(\mathbf{f})$ 为其范数；它是空间 $\Lambda_{\mathbf{F}'}^p$ 上的一个半范数。为使 $M_p(\mathbf{f}) = 0$，必要且充分的是 $\mathbf{f}$ 为标量局部可忽略的。

**a)** 为使 $\mathbf{f} \in \Lambda_{\mathbf{F}'}^p$，必要且充分的是：对每个数值函数 $g \in \mathcal{L}^q$，函数 $g\mathbf{f}$ 都是标量本质 $\mu$-可积的；此时有 $\mathrm{M}_1(g\mathbf{f}) \leqslant \mathrm{M}_p(\mathbf{f})\mathrm{N}_q(g)$。

**b)** 在空间 $\Lambda_{\mathbf{F}'}^1$ 中，试证半范数 $\mathbf{M}_1$ 等价于半范数 $\mathrm{M}_1'(\mathbf{f}) = \sup |\int_{\mathbf{A}} \mathbf{f} d\mu|$，其中 A 取遍 T 的可测子集所成的集；更精确地，$\mathrm{M}_1' \leqslant \mathrm{M}_1 \leqslant 2\mathrm{M}_1'$。由此推出 $\mathrm{M}_p$ 是等价于 $\mathrm{M}_p'(\mathbf{f}) = \sup_{\mathrm{N}_q(g) \leqslant 1} \mathrm{M}_1'(g\mathbf{f})$ 的半范数。

**c)** 取 F 为一个具有可数标准正交基的 Hilbert 空间，取 $\mu$ 为 $T = [0,1]$ 上的 Lebesgue 测度。试证存在 T 到 F 中的一个映射，它不可积但标量可积，并且是可测阶梯函数序列在半范数 $M_1$ 下的极限（参见习题 11）；由此推出：在空间 $\mathcal{L}_{\mathrm{F}}^1$（即 $\mu$-可积函数组成的空间）上，由半范数 $M_1$ 定义的拓扑严格粗于由 $N_1$ 定义的拓扑。对半范数 $M_p$ 与 $N sub p$（$1 \leqslant p < +\infty$）有类似的结果。

$d$）试证：在空间 $\mathcal{L}_{\mathrm{F}^{\prime}}^{\infty}$ 上，$\mathrm{M}_{\infty} = \mathrm{N}_{\infty}$

**e)** 取 F 为一个具有可数标准正交基的 Hilbert 空间，该基排成双重序列 $(\mathbf{e}_{mn})$。设 $\mu$ 是 $T = [0,1]$ 上的 Lebesgue 测度。设 $\mathbf{u}_m$ 是 T 到 F 中的映射，满足 $\mathbf{u}_m(t) = \mathbf{e}_{mn}$（对 $(n - 1)2^{-m} \leqslant t < n2^{-m}$ 及 $1 \leqslant n \leqslant 2^m$），且 $\mathbf{u}_m(1) = 0$；令 $\mathbf{f}_n = \sum_{i=0}^{n} \mathbf{u}_i$。试证：对 $1 \leqslant p < +\infty$，$(\mathbf{f}_n)$ 是 $\Lambda_{\mathrm{F}'}^p$ 中的 Cauchy 序列，但不收敛于 $\Lambda_{\mathrm{F}'}^p$ 中的任何函数。

**f)** 设 $(\mathbf{f}_{n})$ 是空间 $\Lambda_{F'}^{p}$（$1 \leqslant p \leqslant +\infty$）中的 Cauchy 序列；假设存在 T 到 $F'$ 中的映射 f，使得对每个 $z \in F$，函数序列 $\langle z, f_{n} \rangle$ 都依测度收敛于 $\langle z, f \rangle$（第 IV 章 §5 第 11 号）。试证 $f \in \Lambda_{F'}^{p}$，且序列 $(\mathbf{f}_{n})$ 在 $\Lambda_{F'}^{p}$ 中以 f 为极限。

**g)** 取 F 为绝对收敛级数组成的 Banach 空间 $\mathrm{L}^{1}(\mathbf{N})$；其对偶为 $\mathbf{F}^{\prime} = \mathrm{L}^{\infty}(\mathbf{N})$（TVS，IV，§1，习题 1）。设 $\mu$ 是 T = [0,1] 上的 Lebesgue 测度。设 f 是 T 到 $F^{\prime}$ 中的映射，满足 $\mathbf{f}(0) = 0$，且对 $2^{-n-1} < t \leqslant 2^{-n}$，$\mathbf{f}(t)$ 是这样的序列：它的各项皆为零，除了指标为 n 的项等于 $2^{n/p}$（$1 \leqslant p < +\infty$）。试证 f 对 $F^{\prime}$ 上的强拓扑是可测的，且属于 $\Lambda_{\mathrm{F}'}^p$，但任何阶梯函数序列 $(\mathbf{f}_n)$ 都不趋于 $\mathbf{f}$（在空间 $\Lambda_{\mathrm{F}'}^p$ 中）。

## 解答

---
