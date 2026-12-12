## 题面

记号与约定均是 Exer. 15 的。

**a)** 设 $\mu$ 是 G 上的一个有界测度；为使自同态 $\pmb{\gamma}(\mu): f \mapsto \mu * f$ （$\mathrm{L}^p(\mathrm{G}, \beta)$ 的）（ $1 \leqslant p < +\infty$ ）是满射的，必须且只需存在一个 $c_p > 0$ ，使得 $\| \pmb{\mu}^{\vee} * g \|_q \geqslant c_p \| g \|_q$ 对所有 $g \in \mathrm{L}^q(\mathrm{G}, \beta)$ 都成立（其中 $\frac{1}{p} + \frac{1}{q} = 1$ ）（cf. TVS, IV, §4, No. 2, Th. 1 的 Cor. 3 之后的注）。

**b)** 若 $\mu$ 是一个以 $\beta$ 为基的测度，且 G 不是离散的，证明 $\gamma(\mu)$ 对 $1 \leqslant p \leqslant +\infty$ 永远不是满射的（对 $p < +\infty$ ，利用 $a$ ，化归到 $\mu$ 关于 $\beta$ 的密度属于 $\mathcal{K}(\mathrm{G})$ 的情形；对 $p = +\infty$ ，注意对 $f \in \mathrm{L}^1(\mathrm{G}, \beta)$ 与 $g \in \mathrm{L}^\infty(\mathrm{G}, \beta)$ ，$f * g$ 对右一致结构是一致连续的，由此直接论证）。

**c)** 若 G 是交换的，$1 \leqslant p \leqslant 2$ ，且自同态 $\pmb{\gamma}(\mu)$ （$\mathrm{L}^p(\mathrm{G},\beta)$ 的）是满射的，证明它是双射的（用正则化证明：若 $\pmb{\gamma}(\mu)$ 不是单射的，则自同态 $\pmb{\gamma}(\check{\mu})$ （$\mathrm{L}^q(\mathrm{G},\beta)$ 的）不是单射的：利用 Ch. IV, §6, No. 5, Prop. 4 的推论）。

**d)** 取 $\mathbf{G} = \mathbf{Z}$ 且 $\mu = \varepsilon_1 - \varepsilon_0$ ；证明 $\pmb{\gamma}(\mu)$ 在 $\mathrm{L}^p (\mathbf{Z},\beta)$ （凡 $p\neq +\infty$ 者）中都是单射的，但在 $\mathrm{L}^{\infty}(\mathbf{Z},\beta)$ 中不是，而且对 $p$ 的任何值都不是满射的。

## 解答

**a)** 取双线性对偶，则 $T:f\mapsto\mu*f$ 在 $L^p$ 上的转置为 $g\mapsto\check\mu*g$ 在 $L^q$ 上，因左平移的转置是逆左平移。Banach 空间中的有界算子满射当且仅当其转置有正下界。必要性来自开映射定理；反过来，正下界给转置闭像且零核，由闭值域定理及消灭子关系，原算子值域闭且稠密，故满射。这正是题中不等式。

**b)** 设 $\mu\ll\beta$ 且 $G$ 不离散。$\check\mu$ 仍绝对连续，可将其密度在 $L^1$ 中用 $k\in C_c(G)$ 逼近，所有 $L^q$ 卷积算子范数误差都至多该 $L^1$ 误差。对 $1<q\le\infty$，取支承在越来越小的紧单位邻域 $U$ 中的单位 $L^q$ 函数 $g_U=1_U/\|1_U\|_q$，则 $\|g_U\|_1\to0$，因为 $\beta(\{e\})=0$。在固定紧邻域中支承的这些 $g_U$ 满足 $\|k*g_U\|_q\le C\|g_U\|_1$：换元给出核 $k(xy^{-1})\Delta(y)^{-1}$，在 $y$ 落入该紧邻域时一致有界，且 $x$ 限于一个固定紧集。故无正下界，应用 **a)** 排除有限 $p$ 的满射性。

对 $p=\infty$，若算子满射，因它是 $L^1$ 上 $g\mapsto\check\mu*g$ 的转置，开映射和对偶估计将给这个 $L^1$ 算子正下界。在任意小的单位邻域 $U$ 中取两个不交正测度的相对紧开集，选 $g_U$ 为此两集归一化示性函数之差的一半。则 $\|g_U\|_1=1$ 且 $\int g_U=0$。写 $k*g_U$ 为右移 $k*\varepsilon_s$ 的平均，利用零积分得
$$
\|k*g_U\|_1\le \sup_{s\in U}\|k*\varepsilon_s-k\|_1\longrightarrow0 .
$$
于是对 $L^1$ 也无正下界，排除 $p=\infty$。

**c)** 若有非零 $f\in L^p$ 满足 $\mu*f=0$，以紧支承连续近似单位正则化，能取到非零的 $h=f*u$，仍有 $\mu*h=0$。因 $G$ 交换且 $u$ 有界、紧支承，Hölder 给 $h\in L^\infty$，同时 $h\in L^p$，故 $h\in L^q$（$q\ge p$）。交换群的 Haar 测度反演不变，反演后 $\check\mu*\check h=0$，违背 **a)** 的正下界。故算子单射，结合满射可知双射。

**d)** 卷积是 $f(n-1)-f(n)$，其核恰为常数。有限 $p$ 时常数只有零，$p=\infty$ 时有非零常数。在任一 $L^q(\mathbb Z)$（$1\le q\le\infty$），差分算子都没有正下界：取 $g_N(n)=(1-|n|/N)^+$，其差分幅度至多 $1/N$ 且支集有 $O(N)$ 个点，而 $\|g_N\|_q$ 至少为 $cN^{1/q}$（$q=\infty$ 时为一）。反演差分有同样性质。故有限 $p$ 时由 **a)** 知不满射，$p=\infty$ 时由 **b)** 所用的前置转置判据与 $q=1$ 的估计知不满射。

---
