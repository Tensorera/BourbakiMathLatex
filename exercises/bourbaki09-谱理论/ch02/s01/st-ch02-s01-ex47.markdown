## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个非零实数 t，我们记 $s(t) = t/|t|$，并置 $s(0) = 0$（符号函数）。

若 E 是一个拓扑向量空间，$(x_{h})_{h\in\mathbf{Z}}$ 是 E 的元素的一个族，我们称通项为 $x_{h}$ 的级数在 E 中对称收敛到 $x\in E$，如果序列 $(s_{n})_{n\geqslant1}$（由

$$
s _ {n} = \sum_ {- n \leqslant h \leqslant n} x _ {h}
$$

所定义）在 E 中收敛到 $x$。

局部紧拓扑空间 X 上的概率测度是总质量为 1 的正测度。我们用 $\mathcal{P}(\mathrm{X})$ 表示 X 上概率测度所成的集合。

除另有说明外，G 表示一个局部紧交换拓扑群。

设 X 是一个局部紧拓扑空间，$\mu$ 是 X 上的一个概率测度。设 $(f_n)_{n\in \mathbf{N}^*}$ 是 $\mathrm{L}^2 (\mathrm{X},\mu)$ 中的一个规范正交族。设 $(a_{n})_{n\in \mathbf{N}^{*}}$ 是一个复数序列，使得族 $(a_{n}\log (n))_{n\in \mathbf{N}^{*}}$ 属于 $\ell^2 (\mathbf{N}^*)$。

对整数的每个有限集 I，我们用

$$
s _ {\mathrm{I}} = \sum_ {n \in \mathrm{I}} a _ {n} f _ {n},
$$

我们也写 $s_{n} = s_{\{1,\ldots,n\}}$。

**a)** 设 $N \geqslant 1$。存在 $\{1, \ldots, N\}$ 的非空区间的一个族 I 以及一个与 N 无关的常数 $C \geqslant 0$，满足下列条件：

**(i)** $\{1, \ldots, N\}$ 的每个形如 $I = \{1, \ldots, M\}$ 的区间都是 $\mathcal{I}$ 中至多 C log(M + 1) 个区间的不相交并；

**(ii)** 每个整数 $n \in \{1, \ldots, N\}$ 至多属于 I 中的 $C \log(N + 1)$ 个区间。

**b)** 存在常数 C > 0，使得对所有 $N \in N^{*}$，有

$$
\int_ {X} \left(\sup _ {1 \leqslant n \leqslant N} | s _ {n} | ^ {2}\right) d \mu \leqslant C \sum_ {n = 1} ^ {N} | a _ {n} | ^ {2}.
$$

（设 $\tau(x)$ 是 $\leqslant$ N 的最小整数，满足 $\sup_{1\leqslant n\leqslant N}|s_n(x)| = |s_{\tau(x)}(x)|$，并设 $S(x) = s_{\tau(x)}(x)$。设 $\mathcal{I}$ 是如前一问题中的区间族；写

$$
\mathrm{S} = \sum_ {\mathrm{I} \in \mathcal {J}} s _ {\mathrm{I}}
$$

其中 J 是 I 中区间的一个不相交族，然后应用 Cauchy–Schwarz 不等式。）

**c)** 对 $j\in \mathbf{N}^*$，置

$$
\mathrm{S} _ {j} = \sum_ {2 ^ {j} <   n \leqslant 2 ^ {j + 1}} a _ {n} f _ {n}.
$$

通项为 $(j+1)|S_{j}|^{2}$ 的级数在 X 中 $\mu$-几乎处处收敛。

$d)$ 序列 $(s_{2^j}(x))_{j\in \mathbf{N}^*}$ 对 $\mu$-几乎所有的 $x\in X$ 是一个 Cauchy 序列。用 $f(x)$ 表示其极限，它 $\mu$-几乎处处有定义。

**e)** 序列 $(s_n(x))_{n\in \mathbf{N}^*}$ 收敛到 $f(x)$（对 $\mu$-几乎所有的 $x\in X$）。

$f)$ 设 $f\in \mathrm{L}^1 (\mathbf{T})$ 满足

$$
\sum_ {h \in \mathbf {Z}} \log (| h | + 1) ^ {2} | \widehat {f} (h) | ^ {2} <   + \infty .
$$

对几乎所有 $x$，$f$ 的 Fourier 级数在 $x$ 处对称地收敛到 $f(x)$（“Rademacher–Menshov 定理”）。

## 解答

**(a)** 取所有含于 $\{1,\ldots,N\}$ 的二进区间 $\{j2^r+1,\ldots,(j+1)2^r\}$。将 $M$ 的二进展开从大位到小位截成连续区间，得到首段 $\{1,\ldots,M\}$ 的分解，每个尺度至多用一个。每个点在每一尺度也至多属于一个区间；两个所需界由尺度个数给出。

**(b)** 对题意所需的一致常数，右端少了因子 $\log^2(N+1)$。实际由 (a) 的分解与 Cauchy–Schwarz，
$$
\sup_{m\le N}|s_m(x)|^2\le C\log(N+1)\sum_{I\in\mathcal I}|s_I(x)|^2.
$$
积分后正交性给 $\int|s_I|^2=\sum_{j\in I}|a_j|^2$，再用 (a)(ii)，得到 $C'\log^2(N+1)\sum_{j\le N}|a_j|^2$。

为看出印出的无对数一致界失败，在 $\{1,\ldots,N\}$ 上用均匀概率，令
$$
U_{jk}=\frac1N\sum_{r=0}^{N-1}e^{2\pi i r(j-k+1/2)/N},\qquad
f_k(j)=\sqrt N\,U_{jk},\quad a_k=N^{-1/2}.
$$
$U$ 是由离散 Fourier 矩阵共轭的对角酉矩阵，故 $f_k$ 正交归一。$\sum|a_k|^2=1$。对 $N/8\le j\le N/4$，用几何和求 $U_{jk}$ 可知
$$
\operatorname{Im}s_j(j)=\frac1N\sum_{\ell=0}^{j-1}\cot\!\left(\frac{\pi(\ell+1/2)}{N}\right)\ge c\log N.
$$
这些行占固定正比例，所以所求左端至少为 $c'\log^2N$。若仅允许常数依赖于整组数据，则 (e) 下方的分块估计也给出 $\int\sup_m|s_m|^2<\infty$，但这不是题中区间分解给出的一致估计。

**(c)** 正交性给 $\|S_j\|_2^2=\sum_{2^j<n\le2^{j+1}}|a_n|^2$，故题设甚至保证 $\sum_j(j+1)^2\int|S_j|^2<\infty$。由 Tonelli，较弱的题给级数几乎处处收敛。

**(d)** 用 (c) 中较强的平方权及 $\sum_j(j+1)^{-2}<\infty$，Cauchy–Schwarz 给 $\sum_j|S_j(x)|<\infty$ 几乎处处。$S_j=s_{2^{j+1}}-s_{2^j}$，故二进子列收敛。这个论证也给 $\sum_j|S_j|$ 的 $L^2$ 控制。

**(e)** 令 $B_j=\max_{2^j<m\le2^{j+1}}|s_m-s_{2^j}|$。对长度 $2^j$ 的分块应用 (b) 的正确界，
$$
\sum_j\int B_j^2\le C\sum_j(j+1)^2\sum_{2^j<n\le2^{j+1}}|a_n|^2<\infty.
$$
于是 $B_j\to0$ 几乎处处，结合 (d) 得全序列收敛。又 $\sup_m|s_m|\le|s_2|+\sum_j|S_j|+(\sum_j B_j^2)^{1/2}$，故属于 $L^2$。

**(f)** 按顺序 $0,1,-1,2,-2,\ldots$ 枚举 Fourier 指数，系数满足上述加权平方和条件。由 (e) 对该正交系的展开几乎处处收敛。系数还属于 $\ell^2$，故有 $L^2$ 极限 $g$；它与 $f$ 的 Fourier 系数相同，由 $L^1$ Fourier 唯一性 $g=f$ 几乎处处。$L^2$ 极限和已得逐点极限相同（可取 $L^2$ 收敛的几乎处处收敛子列）。对称部分和是这些部分和中的子列。

---
