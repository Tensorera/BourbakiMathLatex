## 题面

设序列 $(a_{k})_{k\geqslant1}$ 由 >0 的数组成，我们令 $s_{n}=nA_{n}=a_{1}+\cdots+a_{n}$ 。对 p<1 与 $\lambda_{k}>0$ ，有

$$
\mu_ {1} s _ {1} ^ {1 / p} + \mu_ {2} s _ {2} ^ {1 / p} + \dots + \mu_ {n} s _ {n} ^ {1 / p} \leqslant \lambda_ {1} a _ {1} ^ {1 / p} + \lambda_ {2} a _ {2} ^ {1 / p} + \dots + \lambda_ {n} a _ {n} ^ {1 / p}
$$

只要 $\mu_1 \geqslant \lambda_1$ ，且对 $k \geqslant 2$ 有 $\mu_k = \left( \lambda_k^q + \delta_k^q \right)^{1/\delta} - \delta_{k+1}$ ，其中 $q = p/(1-p)$ ，$\delta_k \geqslant 0$ 对每个 $k$ 成立，且 $\delta_{n+1} = 0$ （习题 8 的方法）。特别地，有不等式

$$
\sum_ {k = 1} ^ {n} \left((k - p) ^ {1 / q} - k ^ {1 / q}\right) s _ {k} ^ {1 / q} + n ^ {1 / q} s _ {n} ^ {1 / q} \leqslant (1 - p) ^ {1 / q} \sum_ {k = 1} ^ {n} a _ {k} ^ {1 / q}
$$

它们蕴含（令 $\mathrm{A}_n = s_n / n$ ）

$$
\sum_ {k = 1} ^ {n} \mathrm{A} _ {k} ^ {1 / p} + \frac {n}{1 - p} \mathrm{A} _ {n} ^ {1 / p} \leqslant (1 - p) ^ {- 1 / p} \sum_ {k = 1} ^ {n} a _ {k} ^ {1 / p}
$$

（加强的哈代不等式）；

$$
\frac {1}{q} \sum_ {k = 1} ^ {n} \left(b _ {k} - 1\right) A _ {k} ^ {1 / p} + n A _ {n} ^ {1 / p} \leqslant \sum_ {k = 1} ^ {n} a _ {k} ^ {1 / p} b _ {k} ^ {1 / p}
$$

只要 $b_{k} \geqslant 1$ 对一切 $k$ 成立；

$$
\alpha \left(a _ {1} ^ {2} + a _ {2} ^ {2} + \dots + a _ {n} ^ {2}\right) \leqslant a _ {1} ^ {2} + \left(a _ {2} - a _ {1}\right) ^ {2} + \dots + \left(a _ {n} - a _ {n - 1}\right) ^ {2} + \beta a _ {n} ^ {2}
$$

其中 $\alpha = 2(1 - \cos \theta)$ 且 $\beta = 1 - \frac{\sin(n + 1)\theta}{\sin n\theta}$ ，$\theta$ 满足 $0\leqslant \theta < \frac{\pi}{n}$ 。

$\theta = \frac{\pi}{n + 1}$ 的情形；$\theta = \frac{\pi}{2n + 1}$ 的情形。

## 解答

题面的一般式有几处排印错误。$p=0$ 时指数无定义。$n=1$ 的原不等式本已要求 $\mu_1\le\lambda_1$，所以不能假设反向不等式。以下给出适用于 $p<1$、$p\ne0$ 的正确系数及其推论。

写 $r=1/p$，则 $r>1$ 或 $r<0$，$q=1/(r-1)$。当 $\lambda,\delta>0$ 时，函数 $\lambda t^r+\delta(1-t)^r$ 在 $0<t<1$ 严格凸，令其导数为零求得最小值
$$
C(\lambda,\delta)=(\lambda^{-q}+\delta^{-q})^{-1/q}.
$$
$\delta=0$ 时取 $C$ 为相应的极限，即 $r>1$ 时为 $0$，$r<0$ 时为 $\lambda$。对 $k\ge2$ 取 $t=a_k/s_k$ 即得
$$
C(\lambda_k,\delta_k)s_k^r\le\lambda_k a_k^r+\delta_k s_{k-1}^r.
$$
第 $1$ 项直接用 $s_1=a_1$。求和，正确的系数为 $\mu_1=\lambda_1-\delta_2$（也可更小）、$\mu_k=C(\lambda_k,\delta_k)-\delta_{k+1}$（$k\ge2$），其中 $\delta_{n+1}=0$，当 $n=1$ 也按此约定。

**哈代不等式。** 取 $\lambda_k=(1-p)^{-1/q}$，$\delta_k=(k-1)^{-1/q}$（$2\le k\le n$）。这给出的中间不等式为
$$
\sum_{k=1}^n [(k-p)^{-1/q}-k^{-1/q}]s_k^r
  +n^{-1/q}s_n^r\le (1-p)^{-1/q}\sum_{k=1}^n a_k^r.
$$
因为 $x\mapsto x^{-1/q}$ 在 $x>0$ 上凸，由 $k$ 处的切线，
$$
(k-p)^{-1/q}-k^{-1/q}\ge (p/q)k^{-1/q-1}=(1-p)k^{-r}.
$$
再用 $n^{-1/q}s_n^r=nA_n^r$，并除以 $1-p$，得到题中的加强哈代不等式。

**带权不等式。** 保持上述 $\delta_k$，改取 $\lambda_k=b_k^r$，则 $C_k=(k-1+b_k^{-rq})^{-1/q}$（这公式也给出 $C_1=\lambda_1$）。同一切线估计给出
$$
C_k-k^{-1/q}\ge \frac{1-b_k^{-rq}}q\,k^{-r}.
$$
因此正确的左端系数可取 $(1-b_k^{-rq})/q$，末项仍为 $nA_n^r$。若 $p<0$，则 $0<rq<1$，$1-b^{-rq}\le b-1$ 对 $b\ge1$ 成立；因 $q<0$，这便蕴含题面带权式。若 $0<p<1$，题面带权式一般为假。例如 $p=1/2$、$n=2$、$(a_1,a_2)=(1,1/100)$、$(b_1,b_2)=(1,100)$ 时其左端为 $101(101/200)^2$，右端为 $2$。

**二次型。** 令 $u_j=\sin(j\theta)$（$0<\theta<\pi/n$），$\theta=0$ 时令 $u_j=j$ 并按连续极限取 $\beta=-1/n$。则 $u_0=0$，$u_j>0$（$1\le j\le n$），且
$$
u_{j-1}+u_{j+1}=(2-\alpha)u_j,\qquad
u_{n+1}=(1-\beta)u_n .
$$
令 $a_0=0$。把平方项展开，并利用上述两式比较对角系数，得到
$$
\sum_{j=1}^n(a_j-a_{j-1})^2+\beta a_n^2-\alpha\sum_{j=1}^n a_j^2
=\sum_{j=2}^n u_{j-1}u_j
 \left(\frac{a_j}{u_j}-\frac{a_{j-1}}{u_{j-1}}\right)^2\ge0.
$$
等号恰在 $a_j=c u_j$ 时成立。$\theta=\pi/(n+1)$ 给出 $\beta=1$，相当于再加入末端差分 $(a_{n+1}-a_n)^2$，取 $a_{n+1}=0$。$\theta=\pi/(2n+1)$ 时两正弦相等，故 $\beta=0$。这两种边界条件下常数 $2(1-\cos\theta)$ 都由所给非零取等列达到。

---
