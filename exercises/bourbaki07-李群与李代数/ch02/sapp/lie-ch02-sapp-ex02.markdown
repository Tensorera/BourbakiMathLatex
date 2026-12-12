## 题面

**第 2 题**

令 D 为幺半群 $\mathbf{N}^*$ 的全代数（《代数》，第三章，§ 2，第 10 号）。若 $n \in \mathbf{N}^*$，令 $n^\omega$ 表示它在 D 中的像，于是 $1^\omega = 1$，且 $(nm)^\omega = n^\omega m^\omega$ 对 $n$、$m$ 属于 $\mathbf{N}^*$ 成立。D 中每个元素 $f$ 都能唯一地写成级数 $\sum_{i=1}^{\infty}$

$\sum_{n=1}^{\infty} a_n n^\omega$，其中 $a_n \in \mathbf{K}$。

**(a)** 令 $f = \sum_{n=1}^{\infty} a_n n^\omega$ 是 D 中的元素。证明 $f$ 在 D 中可逆，当且仅当 $a_1$ 在 K 中可逆。特别地，若 K 是局部环，则 D 也是局部环。

**(b)** 记 $\zeta = \sum_{n=1}^{\infty} n^{\omega}$，$\mu = \sum_{n=1}^{\infty} \mu(n)n^{\omega}$。证明 $\zeta$ 与 $\mu$ 互为逆元。推出若 $s = \sum_{n} s(n)n^{\omega}$ 和 $t = \sum_{n} t(n)n^{\omega}$ 是 D 中的两个元素，则关系 $s = \zeta$ . $t$ 与 $t = \mu$ . $s$ 等价（Möbius 反演公式的一个变体）。

**(c)** 令 $\mathbf{P}$ 为素数集合。证明族 $(1 - p^{\omega})$ 对 $p\in \mathbf{P}$ 可在 $\mathbf{D}$ 中相乘，并且

$$
\mu = \sum_ {p \in P} ^ {\infty} (1 - p ^ {\omega}) \quad \text { and } \quad \zeta = \prod_ {p \in P} \frac {1}{1 - p ^ {\omega}}.
$$

## 解答

**(a)** 乘法在 $n^\omega$ 上的系数是对 $de=n$ 的有限卷积。故若 $f$ 有逆，其常数系数 $a_1$ 必可逆。反之，若 $a_1$ 可逆，先令 $b_1=a_1^{-1}$，对 $n>1$ 按 $n$ 递增，为使逆元的卷积在 $n$ 处为零，取
$$
b_n=-a_1^{-1}\sum_{\substack{d\mid n\\ d>1}}a_d b_{n/d}.
$$
右端只用到先前的项，所以给出双侧逆（这里乘法交换）。若 $K$ 局部，非单位正是其唯一极大理想；由此判准，$D$ 的非单位恰为取 $a_1$ 后落入该理想的元素，它们构成唯一极大理想，所以 $D$ 局部。

**(b)** $\zeta\mu$ 的 $n^\omega$ 系数为 $\sum_{d\mid n}\mu(d)$，只有 $n=1$ 为 $1$，其余为 $0$，故互逆。分别左乘 $\mu$ 或 $\zeta$ 就得到两个等式互相推出。

**(c)** 对每个 $n$，只有整除 $n$ 的有限多个素数可影响该系数，故两个 Euler 乘积都逐系数有定义。选取每个 $1-p^\omega$ 的非恒定项至多一次，所得 $n$ 系数在 $n$ 无平方因子时为 $(-1)^{\#\{p:p\mid n\}}$，有平方因子时为零，故
$$
\mu=\prod_{p\in P}(1-p^\omega).
$$
题面这里的求和号应为乘积号。分别取逆元，并用几何级数 $(1-p^\omega)^{-1}=\sum_{j\ge0}(p^j)^\omega$，每个 $n$ 由其唯一素因子分解给出系数 $1$，所以 $\zeta$ 等于题中第二个乘积。

---
