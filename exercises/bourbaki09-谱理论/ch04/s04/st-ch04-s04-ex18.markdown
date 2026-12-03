## 题面

除非另有说明，以下巴拿赫空间与希尔伯特空间均假定为复空间。

设 E 为由复数组成的有界序列 $(x_{k})_{k\in\mathbf{Z}}$ 构成的复向量空间。对 E 中每个 $x=(x_{k})$ ，我们记

$$
\| x \| _ {\mathrm{E}} = | x _ {0} | + \sup _ {k \in \mathbf {Z} - \{0 \}} | x _ {k} |.
$$

**a)** 映射 $x \mapsto \|x\|_{\mathrm{E}}$ 是 E 上的一个范数；赋以此范数的空间 E 是巴拿赫空间。

**b)** 设 M > 2 为实数。设 $\lambda = (\lambda_k)_{k \in \mathbf{Z}}$ 为由 $\lambda_0 = M^{-1}$ 与 $\lambda_k = 1$ （$k \neq 0$ ）定义的序列。我们用 u 表示由 $u((x_k)_{k \in \mathbf{Z}}) = (\lambda_k x_{k+1})_{k \in \mathbf{Z}}$ 定义的从 E 到 E 的线性映射。它是 E 的一个连续自同态。

**c)** 以 0 为心、1/M 为半径的开圆盘包含于 u 的预解集。

$d)$ 对每个 $\lambda\in\mathbf{C}$ （满足 $|\lambda|<\inf(M^{-1},\frac{1}{2}-M^{-1})$ ），我们有 $\|\mathrm{R}(u,\lambda)\|\leqslant\mathrm{M}$ 。（利用 IV 第 244 页公式 (6)。）

**e)** 设 $e_{0} \in E$ 为序列 $(x_{k})_{k \in \mathbf{N}}$ ，它由 $x_{0} = 1$ 与 $x_{k} = 0$ （$k \neq 0$ ）定义。设 $\lambda \in C$ 满足 $|\lambda| < \inf(M^{-1}, \frac{1}{2} - M^{-1})$ 。我们有 $\|R(u, \lambda)e_{0}\|_{E} = M$ ，从而 $\|R(u, \lambda)\| = M$ 。

（本例与下一习题中的例子都归于 E. Shargorodsky，“On the level sets of the resolvent norm of a linear operator”，Bull. London Math. Soc. 40 (2008)，493–504。）

## 解答

以 $z$ 表示预解参数，避免与题中的权列混淆。

**(a)** 该范数是零坐标的绝对值与其余坐标的上确界范数之和，满足范数公理，且 $\|x\|_\infty\le\|x\|_E\le2\|x\|_\infty$，故完备。

**(b)** 加权左移在线性空间内定义，且 $\|ux\|_\infty\le\|x\|_\infty$，故 $\|ux\|_E\le2\|x\|_E$。

**(c)** 逆 $T=u^{-1}$ 是加权右移 $(Tx)_k=x_{k-1}/\lambda_{k-1}$，其中从零坐标到第一坐标的权为 $M$，其余为 $1$。若 $X=|x_0|$、$S=\sup_{k\ne0}|x_k|$，则 $\|Tx\|_E\le S+\max(MX,S)\le M(X+S)$，且 $Te_0=Me_1$，所以 $\|T\|=M$。当 $|z|<1/M$ 时，Neumann 级数给
$$
R(u,z)=-\sum_{j\ge1}z^{j-1}T^j.
$$

**(d)** 写 $r=|z|$。在坐标 $k$，$T^j x$ 等于 $x_{k-j}$ 乘以 $M$（若 $1\le k\le j$），否则等于 $x_{k-j}$。当 $k\le0$，级数给出 $|(R(u,z)x)_k|\le S/(1-r)$。当 $k\ge1$，将 $j<k$、$j=k$、$j>k$ 三段分开，得到
$$
|(R(u,z)x)_k|
\le \frac{1-r^{k-1}}{1-r}S
+Mr^{k-1}X+\frac{Mr^k}{1-r}S.
$$
若 $r<1/M$，则 $Mr^k\le r^{k-1}$，故该值至多 $S/(1-r)+MX$。加上零坐标的估计，得到 $\|R(u,z)x\|_E\le 2S/(1-r)+MX$。题设又保证 $r<1/2-1/M<1-2/M$，所以该值至多 $M(S+X)$。

**(e)** 对定义在 $\mathbb Z$ 上的 $e_0$，$T^j e_0=M e_j$，所以预解式的零坐标为零，正坐标为 $-M z^{k-1}$，负坐标为零。因 $|z|<1$，其范数恰为 $M$。结合 (d) 得算子范数为 $M$。

---
