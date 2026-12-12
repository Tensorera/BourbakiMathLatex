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

**a)** 写 $u_z=\langle z,f\rangle$。若 $u_z\in\mathcal L^p$，Hölder 不等式给出 $\int|g u_z|\le N_q(g)N_p(u_z)$，再对 $\|z\|\le1$ 取上确界即得估计。反向由有限测度集的示性函数先得 $u_z$ 局部可测，再由 $L^p$ 与 $L^q$ 的乘积对偶判据得 $u_z\in\mathcal L^p$：若 $u_z$ 不在 $\mathcal L^p$，对模长在有限测度集上的有界截断应用对偶范数公式，可取非负 $g_j$、$N_q(g_j)\le1$，使 $\int g_j|u_z|\ge 4^j$，则 $g=\sum_j2^{-j}g_j\in\mathcal L^q$ 而 $\int g|u_z|=\infty$。截断的范数上确界等于原本质范数，包括 $p=\infty$。

**b)** 对单位测试向量取上确界可得 $M_1'\le M_1$；实数情形用标量函数的正、负集合分别估计，得 $M_1\le2M_1'$。复数情形的常数 $2$ 不成立：在 $[0,1]$ 取 $f(t)=e^{2\pi it}$，则 $M_1=1$、$M_1'=1/\pi$（旋转后取实部为正的半圆）。一般地，对 $u_z$ 将正实部积分随旋转角平均，得到 $N_1(u_z)/\pi$；每个角的该积分由 $M_1'$ 控制。因此复数的最优常数是 $\pi$。由标量对偶范数公式，
$$
M_p(f)=\sup_{N_q(g)\le1}M_1(gf),
$$
遂得 $M_p$、$M_p'$ 等价。

**c)** 习题 11 的 $f$ 的有限段截断为阶梯函数，且 $M_1$ 尾差不超过 $(\sum_{n>m}(2n)^{-2})^{1/2}$。对每个有限 $p$，另取 $v_n$ 在 $n$ 个等长小区间分别取 $n$ 个正交单位向量。则 $N_p(v_n)=1$，而
$$
M_p(v_n)=n^{-1/p}\sup_{\|a\|_2\le1}\|a\|_{\ell^p_n}
=n^{-\min(1/2,1/p)}\longrightarrow0 .
$$
连同 $M_p\le N_p$，这给出严格的粗细关系。

**d)** $M_\infty\le N_\infty$。在每个紧集上，可测函数 $f$ 在零集之外取值于某个可分子空间，因为它在可数个近乎覆盖的紧子集上的像是紧度量集。对该子空间可选 $F$ 单位球中的可数个测试，逐点取得范数上确界：对稠密向量取一列近似赋范的向量，再用连续性推广。去掉可数个标量例外后，$\|f(t)\|\le M_\infty(f)$ 在该紧集上成立，故反向不等式也成立。

**e)** 由 (c) 的同一估计，$M_p(u_m)\le 2^{-m\min(1/2,1/p)}$，故部分和为 Cauchy 列。若有极限 $f$，逐个测试基坐标，得在一个共同零集外，其 $(m,n)$ 坐标等于第 $(m,n)$ 个二进小区间的示性函数。每个 $t<1$ 因而有无穷多个坐标为 $1$，与 $f(t)\in F=F'$ 矛盾。

**f)** 算子 $z\mapsto[\langle z,f_n\rangle]$ 在 Banach 空间 $\mathcal L(F,L^p)$ 中范数收敛。对每个 $z$，其 $L^p$ 极限也是局部依测度极限，故由唯一性等于 $[\langle z,f\rangle]$。极限算子因此正由 $f$ 给出，且有 $M_p(f_n-f)\to0$。

**g)** $f$ 是可数取值的阶梯式映射，有限个给定水平集的紧子集可近乎覆盖 $T$，故强可测。$N_p(\langle z,f\rangle)=2^{-1/p}\|z\|_{\ell^p}\le2^{-1/p}\|z\|_{\ell^1}$。而对任一有限值阶梯函数 $h$，其范数有界于 $C_h$。在第 $n$ 个区间以单位坐标 $z=e_n$ 测试，得
$$
M_p(f-h)\ \ge\ 2^{-1/p}-C_h\,2^{-(n+1)/p}.
$$
令 $n\to\infty$ 给出与 $h$ 无关的严格正距离。

---
