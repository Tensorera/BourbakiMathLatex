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

---
