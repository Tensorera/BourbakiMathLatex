## 题面

我们用 $(1 + \mathbf{X})^{\mathrm{T}}$ 表示元素 $\exp (\mathrm{T}\log (1 + \mathbf{X}))$，它属于 $\mathbf{Q}[[\mathbf{X},\mathrm{T}]]$ 。

a) 证明 $(1 + \mathbf{X})^{\mathrm{T}} = \sum_{n\geqslant 0}\frac{\mathrm{T}(\mathrm{T} - 1)\dots(\mathrm{T} - n + 1)}{n!}\mathbf{X}^{n}$ 。（$\mathbf{X}^n$ 的系数是一个

关于 T 的多项式，其值在 $\mathbf{T} = n\in \mathbf{N}$ 处为已知。）

b) 证明 $(1 + \mathbf{X})^{\mathrm{T}}(1 + \mathbf{X})^{\mathrm{T}} = (1 + \mathbf{X})^{\mathrm{T} + \mathrm{T}}$ 。明确写出由此得到的二项式系数之间的恒等式。证明 $(1 + \mathbf{X} + \mathbf{Y} + \mathbf{XY})^{\mathrm{T}} = (1 + \mathbf{X})^{\mathrm{T}}(1 + \mathbf{Y})^{\mathrm{T}}$ 。

## 解答

**(a)** 记 $L=\log(1+X)$。因为 $L$ 的阶数为 $1$，$\exp(TL)=\sum_{j\ge0}T^jL^j/j!$ 的 $X^n$ 系数是次数至多为 $n$ 的有理系数多项式。对每个整数 $m\ge0$，逐系数代入 $T=m$，由形式指数的乘法公式得
$$
\exp(mL)=\exp(L)^m=(1+X)^m.
$$
因而这个系数多项式在 $T=m$ 处等于 $\binom mn$。它与 $\binom Tn=T(T-1)\cdots(T-n+1)/n!$ 在无穷多个点处相等，故二者相同。对 $n=0$ 取空积为 $1$。

**(b)** 英文原书的右边指数是 $T+T'$，对应左边第二个因子的指数应为 $T'$。在 $\mathbb Q[[X,T,T']]$ 中，由指数的加法公式，
$$
(1+X)^T(1+X)^{T'}
=\exp(TL+T'L)=(1+X)^{T+T'}.
$$
比较 $X^n$ 系数得到
$$
\sum_{j=0}^n\binom Tj\binom {T'}{n-j}=\binom {T+T'}n .
$$
题面两个指数都写成 $T$ 的等式是令 $T'=T$ 后的情形。

此外，$\log(1+X)+\log(1+Y)$ 的指数等于 $(1+X)(1+Y)=1+X+Y+XY$。施加形式对数得到 $\log(1+X+Y+XY)=\log(1+X)+\log(1+Y)$。乘以 $T$ 再取指数，得到 $(1+X+Y+XY)^T=(1+X)^T(1+Y)^T$。

---
