## 题面

除非另有说明，以下的希尔伯特空间均假定为复空间。

我们沿用前面诸习题的记号；特别地，我们考虑实数序列 $\boldsymbol{\mu} = (\mu_n)_{n\in \mathbf{N}}$ ，它满足条件 (24) 且使半双线性形式 $b_{\boldsymbol{\mu}}$ 分离。

**a)** 存在唯一的具有实系数的多项式序列 $(q_{n})_{n\in\mathbf{N}}$ ，使对每个 $s\in C$ ，公式

$$
q _ {n} (s) = b _ {\pmb {\mu}} \Big (1, \frac {p _ {n} - p _ {n} (s)}{\mathrm{X} - s} \Big)
$$

成立（“第二类正交多项式”）。

**b)** 设 $\nu \in \mathcal{M}_{\mathrm{m}}(\mathbf{R})$ 为 $\mathbf{R}$ 上满足 $\nu(x^n) = \mu_n$ （对所有 $n \in \mathbf{N}$ ）的测度。对每个 $s \in \mathbf{C} - \mathbf{R}$ ，我们有

$$
\int_ {\mathbf {R}} \frac {p _ {n} (t)}{t - s} d \nu (t) = q _ {n} (s) + p _ {n} (s) \int_ {\mathbf {R}} \frac {d \nu (t)}{t - s}.
$$

**c)** 设 $s \in C-R$ 。序列 $(p_{n}(s))_{n \in \mathbf{N}}$ 属于 $\ell^{2}(\mathbf{N})$ ，当且仅当序列 $(q_{n}(s))_{n \in \mathbf{N}}$ 属于 $\ell^{2}(\mathbf{N})$ 。（令 $\sigma(s) = \int(t-s)^{-1} d\nu(t)$ ；利用上一问题，证明序列 $(q_{n}(s) + \sigma(s)p_{n}(s))_{n \in \mathbf{N}}$ 属于 $\ell^{2}(\mathbf{N})$ 。）

**d)** 对每个 $n \in \mathbf{N}$ ，公式

$$
a _ {n} (p _ {n + 1} (\mathrm{X}) p _ {n} (\mathrm{Y}) - p _ {n} (\mathrm{X}) p _ {n + 1} (\mathrm{Y})) = (\mathrm{X} - \mathrm{Y}) \sum_ {j = 0} ^ {n} p _ {j} (\mathrm{X}) p _ {j} (\mathrm{Y})
$$

在 $\mathbf{C}[\mathrm{X},\mathrm{Y}]$ 中成立。

**e)** 对每个 $n \in \mathbf{N}$ ，我们有关系式

$$
p _ {n} q _ {n + 1} - p _ {n + 1} q _ {n} = \frac {1}{a _ {n}}.
$$

**f)** 若通项为 $a_{n}^{-1}$ 的级数发散，则测度 $\nu$ 是满足 $\nu(x^{n}) = \mu_{n}$ （对所有 $n \in N$ ）的唯一测度。

## 解答

记 $L(p)=b_\mu(1,p)$，即把 $X^j$ 送到 $\mu_j$ 的线性泛函。

**(a)** 多项式恒等式 $(X^k-s^k)/(X-s)=\sum_{r=0}^{k-1}X^{k-1-r}s^r$ 表明公式右端为 $s$ 的实系数多项式，且在全部复数处的取值唯一确定它。

**(b)** 将分子分成 $p_n(t)-p_n(s)$ 和 $p_n(s)$ 两项。第一项相除后是多项式，积分等于 $L$ 的值，故得公式。

**(c)** $(p_n)$ 在 $L^2(\nu)$ 中为正交规范族，故用 Bessel 不等式可知 $\big(\int p_n(t)/(t-s)\,d\nu(t)\big)_n\in\ell^2$。又
$$
\operatorname{Im}\sigma(s)=\operatorname{Im}(s)\int |t-s|^{-2}\,d\nu(t)\ne0,
$$
因为 $\nu(\mathbb R)=\mu_0>0$。由 (b) 即得双向蕴含。

**(d)** 对第 23 题 (e) 取 $z_j=p_j(X), w_j=p_j(Y)$。各分量由三项递推等于相应变量乘以原分量，代入即得 Christoffel–Darboux 公式。

**(e)** 令 $q_{-1}=0$。把 $Xp_n(X)-s p_n(s)$ 除以 $X-s$，再作用 $L$，可得
$$
a_n q_{n+1}(s)+b_n q_n(s)+a_{n-1}q_{n-1}(s)
=sq_n(s)+L(p_n).
$$
对 $n\ge1$，$L(p_n)=0$，而 $L(p_0)=\sqrt{\mu_0}$。故 $q_0=0$，$a_0q_1=\sqrt{\mu_0}$，并且从 $n=1$ 起 $q_n$ 与 $p_n$ 满足相同齐次递推。该递推使 $a_n(p_nq_{n+1}-p_{n+1}q_n)$ 不随 $n$ 变；其在 $n=0$ 的值为 $p_0\sqrt{\mu_0}=1$。

**(f)** 若某非实 $s$ 使 $(p_n(s))$ 平方可和，则由 (c)，$(q_n(s))$ 也平方可和。由 (e) 和 Cauchy–Schwarz，$\sum a_n^{-1}$ 将绝对收敛，矛盾。因此第 23 题 (j) 的亏指标为零，(n)–(p) 即给出矩测度唯一性；其存在见第 21 题。

---
