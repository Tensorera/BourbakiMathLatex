## 题面

设 $\mathbf{f}$ 是一个 $n$ 次可导的向量函数（在区间 $\mathrm{I} \subset \mathbf{R}$ 上）。证明公式

$$
\mathrm{D} ^ {n} \mathbf {f} \left(e ^ {x}\right) = \sum_ {m = 1} ^ {n} \frac {a _ {m}}{m !} e ^ {m x} \mathbf {f} ^ {(m)} \left(e ^ {x}\right)
$$

在使 $e^{x} \in I$ 的每一点 x 处成立，其中系数 $a_{m}$ 可表为

$$
a _ {m} = \sum_ {p = 0} ^ {m} (- 1) ^ {p} \binom {m} {p} (m - p) ^ {n}
$$

（用 I, p.~41, exerc. 7 的方法，并利用 $e^{x}$ 的泰勒展开）。

## 解答

在 $x$ 处令增量为 $h$；$e^{x+h}-e^x=e^x(e^h-1)$。将这一增量代入 $\mathbf f$ 在 $e^x$ 处的 $n$ 阶泰勒公式。因增量为 $O(h)$，余项为 $o(h^n)$。从 $\mathbf f^{(m)}(e^x)e^{mx}/m!$ 所乘的因子 $(e^h-1)^m$ 中取 $h^n$ 的系数，再乘 $n!$，即得到公式中的 $a_m$。确实，
$$
(e^h-1)^m=\sum_{p=0}^m(-1)^p\binom mp e^{(m-p)h},
$$
其 $h^n$ 项正为 $\sum_{p=0}^m(-1)^p\binom mp(m-p)^n/n!$。相加即得题式。

---
