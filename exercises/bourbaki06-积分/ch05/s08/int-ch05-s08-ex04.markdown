## 题面

**a)** 设 $T, T'$ 为两个无穷远处可数的局部紧空间，$\mu$ 为 T 上的正测度，$\mu'$ 为 $T'$ 上的正测度。证明：对每个 $(\mu \otimes \mu')$ -可测映射 f（把 $T \times T'$ 映入 R 中），函数 $F : t \mapsto \int^{*} |f(t, t')| d\mu'(t')$ 是 $\mu$ -可测的（把 $T'$ 看作递增紧集序列之并）。

**b)** 再假设，对几乎每个 $t \in T$（关于 $\mu$）函数 $f(t, \cdot)$ 是 $\mu'$ -可积的，且对几乎每个 $t' \in T'$（关于 $\mu'$）函数 $f(\cdot, t')$ 是 $\mu$ -可积的；最后，假设函数（关于 $\mu$ 几乎处处有定义）

$t \mapsto \int f(t, t') d\mu'(t')$ 是 $\mu$ -可积的。证明函数（关于 $\mu'$ 几乎处处有定义）$t' \mapsto \int f(t, t') d\mu(t)$ 此时是 $\mu'$ -可积的，且

$$
\int d \mu^ {\prime} (t ^ {\prime}) \int f (t, t ^ {\prime}) d \mu (t) = \int d \mu (t) \int f (t, t ^ {\prime}) d \mu^ {\prime} (t ^ {\prime}).
$$

（由 $a$），存在 $\mathbf{T}$ 的一个分割，由一个 $\mu$ -可忽略集 $\mathbf{N}$ 与一列紧集 $(\mathrm{K}_n)$ 组成，使函数 $f\varphi_{\mathrm{K}_n\times \mathrm{T}'}$ 中每一个都是 $(\mu \otimes \mu')$ -可积的。令

$$
g _ {n} (t ^ {\prime}) = \sum_ {j = 1} ^ {n} \int_ {K _ {j}} f (t, t ^ {\prime}) d \mu (t)
$$

并应用 §5 习题 20。）

**c)** 设 $\mathbf{T}$ 为 $[0,1]$（$\mathbf{R}$ 中的区间），$\mu$ 为 $\mathbf{T}$ 上的 Lebesgue 测度。对每个整数 $n > 0$，令 $\mathrm{A}_n^\prime = \left[\frac{1}{2^n}, \frac{3}{2^{n+1}}\right]$，$\mathrm{A}_n^{\prime\prime} = \left[\frac{3}{2^{n+1}}, \frac{1}{2^{n-1}}\right]$，并在乘积空间 $\mathbf{T} \times \mathbf{T}$ 中令 $\mathrm{B}_n^\prime = \mathrm{A}_n^\prime \times \mathrm{A}_n^\prime$，$\mathrm{B}_n^{\prime\prime} = \mathrm{A}_n^{\prime\prime} \times \mathrm{A}_n^{\prime\prime}$，$\mathrm{C}_n^\prime = \mathrm{A}_n^\prime \times \mathrm{A}_n^{\prime\prime}$，$\mathrm{C}_n^{\prime\prime} = \mathrm{A}_n^{\prime\prime} \times \mathrm{A}_n^\prime$。令 $f(t,t') = 4^{n+1}$ 于 $\mathrm{B}_n^\prime$ 与 $\mathrm{B}_n^{\prime\prime}$ 中，令 $f(t,t') = -4^{n+1}$ 于 $\mathrm{C}_n^\prime$ 与 $\mathrm{C}_n^{\prime\prime}$ 中（对每个整数 $n > 0$），并令 $f(t,t') = 0$ 于 $\mathbf{T} \times \mathbf{T}$ 的其余点处。证明两个积分 $\int d\mu(t') \int f(t,t') d\mu(t)$ 与 $\int d\mu(t) \int f(t,t') d\mu(t')$ 都有定义且相等，但函数 $f$ 关于测度 $\mu \otimes \mu$ 不可积。

## 解答

**a)** 取 $T'$ 中递增紧集 $K_n$ 覆盖 $T'$。由 Tonelli 对第二因子取有限测度 $\mathbf1_{K_n}\mu'$ 的情形，$t\mapsto\int_{K_n}^{*}|f(t,t')|\,d\mu'(t')$ 可测。上积分对递增可测区域的连续性给出 $F$ 为这些函数的上确界。也可直接用本节命题 7 b)，因为 $\mu'$ 适度。

**b)** 两个迭代积分未必相等，原题即使两空间都离散可数也不成立。取 $T=T'=\mathbb N_{\ge1}$ 和两计数测度，设
\[
f(n,m)=\mathbf1_{\{m=n\}}-\mathbf1_{\{m=n+1\}}.
\]
每行与每列有限支，因此逐项绝对可积。每行积分为 0，故题设的迭代积分为 0。第一列积分为 1，其余列积分均为 0，所以反向迭代积分存在而等于 1。题示的 $g_N$ 是 $m\mapsto\mathbf1_{\{m=1\}}-\mathbf1_{\{m=N+1\}}$，逃到无穷远的后一项说明 §5 习题 20 的一致紧尾条件在此缺失。若希望保留两个等式结论，可补加 $\int_T F\,d\mu<\infty$，Tonelli 即给 $f$ 在乘积上可积，从而适用 Fubini。

此外，原假设甚至不能保证反向截面积分本身可积。将上例各行整体改乘 $2^n$；行和仍均为零，第一列为 2，第 $m\ge2$ 列为 $2^m-2^{m-1}$，列和函数不可积。每行每列仍只有有限多个非零项。

**c)** 把题面相邻闭区间相接的端点处任意定义，例如取零。它们只改动两族可数条零测度直线。对固定非端点坐标，某一块中两个半区间等长，正负强度相同，故所对应的两种截面积分均为 0。每个由第 $n$ 层四个方块组成的并中，每块面积是 $4^{-(n+1)}$，所以 $|f|$ 仅在该组四方块上的积分已是 4。各层几乎处处不交，全体绝对积分无穷大。

---
