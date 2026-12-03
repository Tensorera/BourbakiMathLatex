## 题面

除非另有说明，以下巴拿赫空间与希尔伯特空间均假定为复空间。

我们沿用上一习题的记号。我们用 $\varphi_{n}$ 表示 $\mathrm{SL}_{q}$ 的属于特征值 $\lambda_{n}$ 且满足 $\varphi_{n}^{\prime}(0)=\lambda_{n}$ 的唯一特征函数。

**a)** 设 $\mathrm{M} = \sup \{q(x)\}$ 。对每个 $n \in \mathbf{N}$ ，我们有

$$
\pi^ {2} (n + 1) ^ {2} \leqslant \lambda_ {n} \leqslant \pi^ {2} (n + 1) ^ {2} + \mathrm{M},
$$

并且此外

$$
\lambda_ {n} = \pi^ {2} (n + 1) ^ {2} \Bigl (1 + \mathrm{O} \Bigl (\frac {1}{n ^ {2}} \Bigr) \Bigr)
$$

当 $n \rightarrow +\infty$ 时成立。

**b)** 设 $s > 0$ 。设 $f \in \mathcal{C}^2([0,1])$ 满足

$$
- f ^ {\prime \prime} + s ^ {2} f = - q f, \qquad f (0) = 0, \quad f ^ {\prime} (0) = s.
$$

于是我们有 $(1-s^{-1}u_{s})f=g_{s}$ ，其中 $g_{s}(x)=\sin(sx)$ ，而 $u_{s}$ 是 $\mathcal{C}([0,1])$ 上由下式给出的积分算子：

$$
u _ {s} (f) (x) = \int_ {0} ^ {x} \sin (s (x - y)) q (y) f (y) d \mu (y).
$$

**c)** 当 $s$ 充分大时，我们有 $s \notin \operatorname{Sp}(u_s)$ 。

**d)** 对每个固定的 x，我们有

$$
\varphi_ {n} (x) = \sin ((n + 1) x) + \mathrm{O} (n ^ {- 1})
$$

当 $n \rightarrow +\infty$ 时成立。

## 解答

**(a)** 第 20 题的 $T_q=T_0+M_q$ 有紧逆，可由第 22 题的连续 Green 核得到，也可直接看出：$T_q\ge\pi^2 I$ 且自伴，故其闭值域的正交补为零，所以满射。$T_q^{-1}=T_0^{-1}(I-M_qT_q^{-1})$，右侧第一个因子在正弦基上对角且特征值趋零，故紧。由正紧逆的谱定理，$T_q$ 有正交特征基，并可应用特征值的极小极大公式。在共用定义域内，
$$
\langle f,T_0 f\rangle\le\langle f,T_qf\rangle
\le\langle f,T_0 f\rangle+M\|f\|^2 .
$$
对每个维数为 $n+1$ 的子空间取单位向量的最大 Rayleigh 商，再对这些子空间取下确界，得到题给两侧估计。这个公式由特征基直接验证：前 $n+1$ 个特征向量给上界，任一 $n+1$ 维空间含垂直于前 $n$ 个特征向量的非零向量，给下界。将误差 $0\le\lambda_n-\pi^2(n+1)^2\le M$ 除以 $\pi^2(n+1)^2$ 得渐近式。

**(b)** 原题微分方程的 $+s^2 f$ 与正弦积分式不相容。按字面，$f''-s^2 f=q f$，所以初值解满足
$$
f(x)=\sinh(sx)+\frac1s\int_0^x\sinh(s(x-y))q(y)f(y)\,dy .
$$
取 $q=0$ 即反驳题给的正弦公式。对应第 20 题的正确方程是 $-f''-s^2 f=-q f$，即 $f''+s^2 f=q f$。对连续函数 $qf$ 进行常数变易，或直接对积分按 $x$ 微分两次，再核对初值，得到
$$
f(x)=\sin(sx)+\frac1s\int_0^x\sin(s(x-y))q(y)f(y)\,dy ,
$$
即题给 $(I-s^{-1}u_s)f=g_s$。

**(c)** $\|u_s\|_{\mathcal L(C([0,1]))}\le M$，因为 $|\sin|\le1$ 且积分区间长度不超过 $1$。故 $s>M$ 时，$sI-u_s$ 由 Neumann 级数可逆。

**(d)** 令 $s_n=\sqrt{\lambda_n}$，并用 $f_s$ 表示第 20 题中 $f_s'(0)=s$ 的解。对 $s>M$，(b)、(c) 给
$$
\|f_s-\sin(s\,\cdot)\|_\infty\le\frac{M}{s-M}.
$$
又由 (a)，$s_n=\pi(n+1)+O(n^{-1})$。因 $x\in[0,1]$，正弦函数的 Lipschitz 性给出一致渐近式
$$
f_{s_n}(x)=\sin(\pi(n+1)x)+O(n^{-1}).
$$
题首指定的归一化为 $\varphi_n'(0)=\lambda_n=s_n^2$，所以 $\varphi_n=s_n f_{s_n}$，从而正确的式子是 $\varphi_n(x)/s_n=\sin(\pi(n+1)x)+O(n^{-1})$。题末既漏写 $\pi$，也与题首归一化不一致。取 $q=0$ 实有 $\varphi_n(x)=\pi(n+1)\sin(\pi(n+1)x)$，在 $x=1/2$ 处随偶数 $n$ 的绝对值无界，直接反驳字面式。

---
