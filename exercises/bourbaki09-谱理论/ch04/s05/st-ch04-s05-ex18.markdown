## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

设 n 为整数 ≥ 1。我们用 D 表示 L²(T\^{}n) 上以 C∞(T\^{}n) 为定义域、满足

$$
\mathrm{D} (\varphi) = - \sum_ {i = 1} ^ {n} \partial_ {i} ^ {2} \varphi
$$

（对所有 $\varphi\in\mathcal{C}^{\infty}(\mathbf{T}^{n})$ ）的部分算子，

**a)** 部分算子 D 本质自伴。我们用 $\Delta$ 表示它的闭包。

**b)** 部分算子 $\Delta$ 自伴且正。

**c)** 部分算子 $\Delta$ 有紧预解式。

$d)$ 设 $\lambda\in\mathbf{R}$ 。我们有 $\lambda\in\mathrm{Sp}(\Delta)$ 当且仅当存在自然数 $k_{1},\ldots,k_{n}$ 使 $\lambda=4\pi^{2}(k_{1}^{2}+\cdots+k_{n}^{2})$ 。

**e)** 设 $\lambda$ 为 $\Delta$ 的一个特征值；用 $N(\lambda)$ 表示相应特征空间的维数。我们有

$$
\sum_ {\lambda \leqslant \mathrm{T}} \mathrm{N} (\lambda) = c _ {n} \mathrm{T} ^ {n / 2} + \mathrm{O} (\mathrm{T} ^ {(n - 1) / 2})
$$

当 T → +∞ 时成立。

$f)$ 若 $n \geqslant 2$ ，则 $\limsup_{\lambda} N(\lambda) = +\infty$ 。（在 $n = 2$ 的情形，考虑 $\lambda = 4\pi^2 m$ ，其中 $m$ 是形如 $4k + 1$ 的素数的乘积。） $g)$ 若 $n = 1$ 或 $n = 2$ ，我们有

$$
\operatorname{Card} (\operatorname{Sp} (u) \cap [ 0, \mathrm{T} ]) = o (\mathrm{T}),
$$

并且若 $n\geqslant 3$ ，我们有

$$
\liminf _ {T \to + \infty} \frac {1}{T} \operatorname{Card} (\operatorname{Sp} (u) \cap [ 0, T ]) > 0.
$$

## 解答

取 $\mathbf T^n=\mathbb R^n/\mathbb Z^n$，以 $e_k(x)=e^{2\pi i k\cdot x}$（$k\in\mathbb Z^n$）为 Fourier 正交归一基，写 $\lambda_k=4\pi^2|k|^2$。

**a)、b)** 在 Fourier 等距下，算子 $D$ 是对角乘法 $\widehat f(k)\mapsto\lambda_k\widehat f(k)$ 的限制。该实对角乘法在最大域 $\{(a_k)\in\ell^2:\sum_k\lambda_k^2|a_k|^2<\infty\}$ 自伴且正。有限支撑序列对应三角多项式，截断近似在图范数下成立，故这些序列构成该算子的一个核心域。于是 $D$ 的闭包就是该最大乘法算子 $\Delta$。

**c)** $(1+\Delta)^{-1}$ 的对角系数 $(1+\lambda_k)^{-1}$ 趋于零，是有限秩截断的范数极限，故紧。预解恒等式遂给出各预解式皆紧。

**d)** 每个 $\lambda_k$ 都是特征值。这些值在任一有界区间中有限，故形成闭集；在其外的点到该集合的距离为正，对角取逆得到有界预解式。由于平方忽略正负号，这恰是题中以非负整数表示的集合。

**e)** $N(\lambda)$ 是满足 $\lambda_k=\lambda$ 的整数向量个数。置 $R=\sqrt{T}/(2\pi)$，则左端是 $\mathbb Z^n$ 在半径 $R$ 闭球中的点数。以边长 $1$ 的单位方块为每个整数格点的区域，相关方块之并介于半径 $R-\sqrt n/2$ 与 $R+\sqrt n/2$ 的球之间。球体积比较给出
$$
\sum_{\lambda\le T}N(\lambda)
=\omega_nR^n+O(R^{n-1}),\qquad
c_n=\omega_n/(2\pi)^n,
$$
其中 $\omega_n$ 为单位球体积。

**f)** 取 $r$ 个互异素数 $p_j\equiv1\bmod4$，令 $m=\prod_j p_j$。这样的素数有无穷多个：若 $p_1,\ldots,p_r$ 已列出，$(2p_1\cdots p_r)^2+1$ 的任一素因子均不在表中，且因 $-1$ 为其模平方而为 $1\bmod4$。在 Euclid 环 $\mathbb Z[i]$ 中，每个 $p_j$ 分裂为一对不相伴的共轭素元 $\pi_j,\bar\pi_j$，因为 $-1$ 模 $p_j$ 有平方根，故 $p_j$ 在该环不是素元，而其范数为 $p_j^2$。从各对中独立选一因子作乘积，由唯一分解得到 $2^r$ 个互异 Gaussian 整数，范数均为 $m$。它们给出 $2^r$ 个二维整数格点；高维时补零即可。因此相应重数无上界且特征值可趋于无穷。

**g)** 题中的 $u$ 指 $\Delta$。$n=1$ 时不同特征值的个数为 $O(\sqrt{T})$。$n=2$ 时，若素数 $p\equiv3\bmod4$ 整除 $a^2+b^2$，则 $p$ 整除 $a,b$，因此排除模 $p^2$ 中可被 $p$ 整除却不可被 $p^2$ 整除的 $p-1$ 个剩余类。对任意有限个此类素数，中华剩余定理给出可表示整数的上密度至多 $\prod_p(1-1/p+1/p^2)$。这些素数的倒数和发散：对 $s>1$，比较 $\zeta(s)$ 与 Dirichlet 特征 $\chi_4$ 的 $L(s,\chi_4)$ 的 Euler 乘积，有
$$
\log\zeta(s)-\log L(s,\chi_4)
=2\sum_{p\equiv3\ (4)}p^{-s}+O(1)
$$
（$p=2$ 项及二次以上项统一有界）。当 $s\downarrow1$，前一函数发散而 $L(s,\chi_4)\to 1-1/3+1/5-\cdots=\pi/4$，由交错级数余项一致有界得此极限。故有限乘积可做到任意小，二维可表示整数的密度为零，所求个数为 $o(T)$。当 $n\ge3$，Legendre 三平方定理表明每个 $8j+1$ 都可表示为三个平方之和，添零即得更高维表示。因此对应计数的下极限至少为 $1/(32\pi^2)>0$。

---
