## 题面

¶ 设 K 为一个域，无论交换与否，E 为左向量空间 $\mathrm{K}_{s}^{(\mathbf{N})}$ ，并设 $(e_{n})_{n\in\mathbf{N}}$ 为该空间的典范基。另一方面，设 $\sigma$ 是 K 的一个自同态，且 d 是 K 到自身的一个 $(\sigma,1_{\mathbf{K}})$ -导子（习题 1），换言之，即 K 到自身的一个加法映射，使得

$$
d (\xi \eta) = (d \xi) \sigma (\eta) + \xi (d \eta).
$$

E 的元素是形如 $\alpha_{n}e_{n}$ 的乘积的线性组合，并且在 E 上定义了一个乘法（E × E 到 E 中的 Z-双线性映射），其条件为

$$
\begin{array}{l} (\alpha e _ {n}) (\beta e _ {m}) = (\alpha e _ {n - 1}) (\sigma (\beta) e _ {m + 1} + (d \beta) e _ {m}) \text { for } n \geqslant 1 \\ (\alpha e _ {0}) (\beta e _ {m}) = (\alpha \beta) e _ {m}. \end{array}
$$

因此，在 E 上定义了一个（一般是非交换的）环结构，以 $e_{0}$ 为单位元（与 K 的元素 l 等同）。若记 $X = e_{1}$ ，则 $e_{n} = X^{n}$ 对于 $n \geqslant 1$ ，从而 E 的元素可以写成

$$
\alpha_ {0} + \alpha_ {1} X + \dots + \alpha_ {n} X ^ {n},
$$

根据乘法规则

$$
\mathrm{X} \alpha = \sigma (\alpha) \mathrm{X} + (d \alpha) \quad \text { for } \quad \alpha \in \mathrm{K}.
$$

这个环记作 K[X; σ, d] ，并称为关于 σ 和 d 的、系数在 K 中的 X 的非交换多项式环。 对于 E 中的一个非零元素 $z = \sum_{j} \alpha_{j} X^{j}$ ，次数 deg(z) 是使得 $\alpha_{j} \neq 0$ 的最大整数 j。

(a) 证明：如果 $u, v$ 是两个元素 $\neq 0$ （属于 $E$ ），那么：

$$
\begin{array}{r l} u v \neq 0 & \text { and } \quad \deg (u v) = \deg (u) + \deg (v); \\ \deg (u + v) & \leqslant \sup (\deg (u), \deg (v)) \quad \text { if } u + v \neq 0. \end{array}
$$

此外，若 $\deg(u) \geqslant \deg(v)$ ，则存在 E 中的两个元素 w, r ，使得 $u = wv + r$ ，并且要么 r = 0，要么 $\deg(r) < \deg(v)$ （E 中的“欧几里得除法”）。

(b) 反之，设 R 是一个环，且存在一个映射 $u \mapsto \deg(u)$ ，它把集合 $R'$ （由 R 中 $\neq 0$ 的元素组成）映入 N，并满足 (a) 的条件。证明由 0 与非零元素 $u \in R$ （满足 $\deg(u) = 0$ ）组成的集合 K 是一个（未必交换的）域。若 $K \neq R$ 且 $x$ 是 R 中的一个元素，使得整数 $\deg(x) > 0$ 为尽可能小的，证明

R 的每个元素都可以唯一地写成形式 $\sum_{i} \alpha_j x^j$ ，其中 $\alpha_j \in K$ 。（要看出 R 的每个元素都具有这种形式，可用反证法论证，考虑一个 $u \in R$ （不具有这种形式的元素），且对它而言 $\deg(u)$ 是尽可能小的。）证明存在 K 的一个自同态 $\sigma$ 和 K 的一个 $(\sigma, 1_K)$ -导子 $d$ ，使得 $x\alpha = \sigma(\alpha)x + d\alpha$ 对所有 $\alpha \in K$ 成立。由此推出 R 同构于一个域或一个环 K[X; $\sigma, d]$ 。

## 解答

对左系数写法 $Xa=\sigma(a)X+d(a)$，结合律要求的是
$$
d(ab)=\sigma(a)d(b)+d(a)b.
$$
这一点由计算 $X(ab)=(Xa)b$ 的常数项得到。题面给的是相反的扭曲规则，在非交换情形不能替代它。例如取实四元数除环，$\sigma$ 为以 $i$ 共轭，$d(a)=j\sigma(a)-aj$。它满足所印规则，但 $d(ij)=0$，而 $\sigma(i)d(j)+d(i)j=4i$。因此一般情况下题面先声称的环结构并不存在；以下用与所写乘法相容的规则解决 (a) 和 (b)。

为验证构造，在给定左向量空间上以 $L_a$ 表示左乘 $a$，令加法算子 $T$ 把 $be_n$ 送到 $\sigma(b)e_{n+1}+d(b)e_n$。正确的规则给出
$TL_a=L_{\sigma(a)}T+L_{d(a)}$。所以有限和 $\sum L_{a_n}T^n$ 构成一个结合环。因为 $\sigma(1)=1,d(1)=0$，在 $e_0$ 上求值将它双射到给定左向量空间，且搬运过来的乘法正是题目的递归。另一方面，$e_0$ 是单位，$e_n=e_1^n$。

**(a)** 若最高项是 $a_mX^m,b_nX^n$，则乘积的最高系数是 $a_m\sigma^m(b_n)\ne0$，因为除环的含幺自同态是单射。得乘积次数相加；和的次数上界直接来自系数。若 $m\ge n$，用左倍元 $cX^{m-n}v$ 消去 $u$ 的最高项，其中 $c=a_m\sigma^{m-n}(b_n)^{-1}$。反复降次得到所述除法。

**(b)** 假设 $R$ 非零。由次数相加得 $\deg1=0$，加法上界、乘法相加和 $\deg(-a)=\deg a$ 给出 $K$ 为子环。对次数为零的 $a\ne0$，用除法将 $1$ 除以 $a$，余式只能为零，故有 $w a=1$。无零因子而 $(aw-1)a=0$，所以 $aw=1$，且 $w$ 的次数也是零。这样 $K$ 为除环。

若 $R\ne K$，令 $x$ 的正次数 $\delta$ 最小。把次数至少 $\delta$ 的 $u$ 除以 $x$，写作 $u=w x+r$，其中 $r\in K$，$w$ 的次数严格较小。对 $\deg u$ 归纳得到 $\sum a_j x^j$ 的展开。非零项 $a_jx^j$ 的次数各为 $j\delta$，最高一项不能与低项抵消，故展开唯一。于是 $xa=\sigma(a)x+d(a)$ 定义两加法映射，其乘法性质由比较 $x(ab)$ 与 $(xa)b$ 的一次、零次系数得到：$\sigma(ab)=\sigma(a)\sigma(b)$，$d(ab)=\sigma(a)d(b)+d(a)b$。又 $x1=x$ 给出 $\sigma(1)=1,d(1)=0$。因此 $R$ 由这个正确的扭曲规则重建，或者 $R=K$。

---
