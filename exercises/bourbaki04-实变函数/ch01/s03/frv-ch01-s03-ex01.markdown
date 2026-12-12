## 题面

在与 I, p.~20 的命题 2 相同的假设下，证明公式

$$
[ \mathbf {f} ^ {(n)}. \mathbf {g} ] = \sum_ {p = 0} ^ {n} (- 1) ^ {p} \binom {n} {p} D ^ {n - p} [ \mathbf {f}. \mathbf {g} ^ {(p)} ].
$$

## 解答

对右端逐项应用 Leibniz 公式。固定 $0\le j\le n$，$[f^{(n-j)}.g^{(j)}]$ 的系数为
$$
\sum_{p=0}^j(-1)^p\binom np\binom{n-p}{j-p}
=\binom nj\sum_{p=0}^j(-1)^p\binom jp .
$$
二项式定理给出当 $j>0$ 时为零，$j=0$ 时为一，故右端恰等于左端。

---
