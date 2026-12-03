## 题面

除非另有说明，以下巴拿赫空间与希尔伯特空间均假定为复空间。

设 E 为希尔伯特空间 $\ell_2(\mathbf{N}^*)$ 。设 $(\alpha_n)_{n \in \mathbf{N}^*}$ 为一列 $\geqslant 2$ 的实数，使得 $\alpha_n$ 趋于 $+\infty$ （当 $n \to +\infty$ ）。令 $\beta_n = 1 + \alpha_n^{-1}$ （对所有 $n \in \mathbf{N}^*$ ）。

**a)** 设 $\mathrm{F}\subset \mathrm{E}$ 为由满足下列条件的序列 $(x_{k})_{k\in \mathbf{N}^{*}}\in \mathrm{E}$ 组成的空间：级数

$$
\sum_ {n \in \mathbf {N} ^ {*}} \alpha_ {n} ^ {2} | x _ {2 n} | ^ {2}
$$

收敛。它是 E 的一个稠密子空间。

**b)** 存在 E 上以 F 为定义域的一个闭部分算子 $u$ ，使得对 F 中每个 $x = (x_{k})_{k \in \mathbf{N}^{*}}$ ，我们有 $u(x) = (y_{k})$ ，其中

$$
\binom{y _ {2 k - 1}}{y _ {2 k}} = \left( \begin{array}{c c} 0 & \alpha_ {k} \\ \beta_ {k} & 0 \end{array} \right) \binom{x _ {2 k - 1}}{x _ {2 k}}
$$

对所有 $k \in \mathbf{N}^*$ 成立。

**c)** 设 $u_{n}$ 为自同态

$$
x \mapsto \left( \begin{array}{c c} 0 & \alpha_ {n} \\ \beta_ {n} & 0 \end{array} \right) x
$$

（配备典范内积的希尔伯特空间 $C^{2}$ 上的）。对每个 $\lambda \in C$ （满足 $|\lambda| < 1$ ），$u_{n}$ 在 $\lambda$ 处的预解式有定义，并且我们有

$$
\lim _ {n \to + \infty} \| \mathrm{R} (u _ {n}, \lambda) \| = 1.
$$

**d)** 对每个 $n \in N^{*}$ 与每个 $\lambda \in C$ （满足 $|\lambda| < \frac{1}{2}$ ），我们有 $\|R(u_{n}, \lambda)\| < 1$ 。

**e)** 以 0 为心、半径 $\frac{1}{2}$ 的开圆盘包含于 u 的预解集，且我们有 $\|R(u,\lambda)\|=1$ 对所有 $\lambda\in C$ （满足 $|\lambda|<\frac{1}{2}$ ）成立。

## 解答

**(a)** 所定义的 $F$ 是线性子空间且含有限支撑序列，所以稠密。

**(b)** 按坐标定义 $u$。因 $\beta_n\le3/2$，对 $x\in \ell^2$，各块作用后的序列平方可和恰当且仅当 $\sum_n\alpha_n^2|x_{2n}|^2<\infty$，故定义域正为 $F$。若 $x^{(j)}\to x$、$u x^{(j)}\to y$，逐块极限给 $y_n=u_n x_n$（这里 $x_n,y_n$ 指第 $n$ 个二元块）。因 $y\in E$，便有 $x\in F$、$u x=y$，所以闭。

**(c)** 记 $\alpha=\alpha_n,\beta=\beta_n$。$\alpha\beta=\alpha+1\ge3$，故 $|\lambda|<1$ 时存在逆，且
$$
R(u_n,\lambda)=\frac1{\lambda^2-\alpha\beta}
\begin{pmatrix}\lambda&\alpha\\ \beta&\lambda\end{pmatrix}.
$$
当 $n\to\infty$，此矩阵在范数中趋于 $\begin{pmatrix}0&-1\\0&0\end{pmatrix}$，其范数为 $1$。

**(d)** 令 $r=|\lambda|$、$B=\lambda I-u_n$。$B^*B-I$ 的两个对角元分别为 $r^2+\beta^2-1$、$r^2+\alpha^2-1$，皆为正，非对角元的模不超过 $r(\alpha+\beta)$。于是其行列式至少为
$$
(\alpha^2-1)(\beta^2-1)+r^4-2r^2(1+\alpha\beta).
$$
因 $\beta^2-1\ge2/\alpha$ 且 $\alpha\ge2$，乘积至少为 $3\alpha/2$；而 $r<1/2$ 时所减项不超过 $(\alpha+2)/2$。下界至少为 $\alpha-1>0$。故 $B^*B-I$ 正定，得到 $\|B^{-1}\|<1$。

**(e)** 对 $|\lambda|<1/2$，各块的逆一致有界，故直和是 $E$ 上的有界算子，范数为各块范数的上确界。若 $x$ 为以该逆作用于 $y$ 的结果，逐块有 $u_n x_n=\lambda x_n-y_n$；右端平方可和，故 $x\in F$，这证明直和确为 $(\lambda I-u)^{-1}$。由 (c)、(d)，其范数恰为 $1$。

---
