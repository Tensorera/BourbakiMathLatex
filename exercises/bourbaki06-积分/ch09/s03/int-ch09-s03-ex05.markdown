## 题面

设 $\mathbf{E}$ 为一个集合，$\mathfrak{T}$ 为 $\mathbf{E}$ 的子集所成的一个 σ-集环，$m$ 为 $(\mathbf{E},\mathfrak{T})$ 上的一个抽象测度，$p\geqslant 1$ 为一个有限实数。对每个数值函数 $f$（$\mathbf{E}$ 上的），置 $\mathrm{N}_p(f) = m^* (|f|^p)^{1 / p}$，并用 $\mathcal{F}^p$ 表示函数 $f$（使 $\mathrm{N}_p(f)$ 为有限）所成的集合（cf. §1, Exer. 4）。给向量空间 $\mathcal{F}^p$ 赋以半范数 $\mathrm{N}_p$，对它而言该空间是完备的。

**a)** 设 $\mathcal{N}$ 为使 $m^{*}(|f|)=0$ 的函数 f 所成的集合，$\mathcal{V}$ 为由属于 $\mathcal{M}$ 的有限函数生成的向量空间，$\mathcal{L}^{p}$ 为 $\mathcal{F}^{p}$ 中包含集合 $A\in \mathfrak{T}$（使 $m^{*}(A)$ 为有限）的特征函数的最小闭线性子空间。证明 $\mathcal{L}^{p}=\mathcal{N}+(\mathcal{V}\cap\mathcal{F}^{p})$。

**b)** 把 Lebesgue 定理（Ch. IV, §3, No. 7, Th. 6）推广到目前的情形，并特别考察 $p = 1$ 的情形（此时应定义函数 $f \in \mathcal{L}^1$ 的积分）。

**c)** 称 $\mathbf{A}$（$\mathbf{E}$ 的一个子集）是 $m$ -可积的，如果 $\varphi_{\mathbf{A}} \in \mathcal{L}^1$。证明此时存在集合 $\mathbf{A}' \in \mathfrak{T}$，使得 $m^{*}(\mathbf{A} \cap \mathbb{C}\mathbf{A}') = m^{*}(\mathbf{A}' \cap \mathbb{C}\mathbf{A}) = 0$。在 $m(\mathbf{E})$ 有限的情形，逆命题成立。

## 解答

写 $m^*$ 为习题 4(b) 的外积分。由 §1 习题 4，$\mathcal F^p$ 的半范数拓扑完备。若 $m^*(A)=0$，则可用可测上界 $g_j\ge\mathbf1_A$ 使 $\int g_j<2^{-j}$；可测集 $\bigcap_j\{g_j\ge1\}$ 是包含 $A$ 的零集。故外零集总有可测零集覆盖。由 §1 习题 2，$\mathcal N$ 是在外零集外为零的函数空间，正是 $N_p$ 的核。

**a)** $\mathcal V$ 是所有有限实可测函数的空间，因为每个这样的函数是其正负部之差。若 $u\ge0$ 可测且 $N_p(u)<\infty$，用习题 3(e) 的有限值阶梯函数 $s_n\uparrow u$。每个 $s_n$ 的正值块都在 $\{u\ge 2^{-n}\}$ 内，该集测度有限，因为 $2^{-np}\mathbf1_{\{u\ge2^{-n}\}}\le u^p$。因此 $s_n$ 属于题定义的生成空间。由单调收敛应用于 $u^p-(u-s_n)^p$，知 $N_p(u-s_n)\to0$。再对正负部分分别应用，得 $\mathcal V\cap\mathcal F^p\subset\mathcal L^p$。半范数的核包含在零的闭包内，因此也在 $\mathcal L^p$ 中。

反之，对 $f\in\mathcal L^p$ 取生成空间的阶梯函数列 $s_n$ 逼近 $f$，并取子序列使 $\sum_n N_p(s_n-f)<\infty$。由 §1 习题 4(a)，$\sum_n |s_n-f|$ 有有限 $N_p$，所以在一个外零集之外有限。因此 $s_n\to f$ 几乎处处。把此零集置于可测零集内，并把其上的极限改置零，即得到一个有限可测的 $u$ 与 $f$ 几乎处处相等。于是 $u\in\mathcal F^p$ 且 $f-u\in\mathcal N$，得所求等式。

**b)** 设 $f_n\in\mathcal L^p$ 几乎处处收敛至有限的 $f$，且 $|f_n|\le g$ 几乎处处，$m^*(g^p)<\infty$。由外积分定义取可测 $H\ge g^p$ 且 $\int H<\infty$。由 a) 各 $f_n$ 有有限可测代表，合并其所有例外集和收敛、控制的例外集，再包含于一个可测零集。把该集上代表统一置零，则极限给出一个可测代表 $u$，且 $|u|^p\le H$ 几乎处处。所以 $f\in\mathcal L^p$，并且 $|f_n-f|^p$ 的可测代表由 $2^p H$ 控制且逐点趋零。对它应用控制收敛（可由单调收敛及 Fatou 引理导出），得 $N_p(f_n-f)\to0$。

当 $p=1$，用 a) 中的有限可测代表 $u$ 定义 $\int f\,dm=\int u^+\,dm-\int u^-\,dm$。两项均有限，代表的选择只在零集上变化，故定义良好。线性来自可测积分，且 $|\int f\,dm|\le N_1(f)$，从而上述收敛也导出积分收敛。

**c)** 若 $\mathbf1_A\in\mathcal L^1$，选可测代表 $u$，并取 $A'=\{u>1/2\}$，则 $A\mathbin\triangle A'$ 外测度为零，得到所称两式。若 $m(E)<\infty$ 且有这样的 $A'$，则 $\mathbf1_{A'}\in\mathcal L^1$，而差在外零集之外为零，故由 a) 得 $\mathbf1_A\in\mathcal L^1$。反向实际上只需要 $m(A')<\infty$。

---
