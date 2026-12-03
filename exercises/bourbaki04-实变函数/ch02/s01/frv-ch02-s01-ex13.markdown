## 题面

¶ 设 $f$ 是紧区间 $[a, b]$ 上的实规则函数。令

$$
r (n) = \frac {b - a}{n} \sum_ {k = 1} ^ {n} f \left(a + k \frac {b - a}{n}\right) - \int_ {a} ^ {b} f (t) d t.
$$

a) 证明：若 $f$ 在 $[a, b]$ 上递增，则

$$
0 \leqslant r (n) \leqslant \frac {b - a}{n} \Bigl (f (b) - f (a) \Bigr).
$$

b) 若 $f$ 连续且在 $[a, b[$ 上有一个有界的规则右导数，证明有 $\lim_{n\to \infty}nr(n) = \frac{b - a}{2} (f(b) - f(a))$（令 $x_{k} = a + k\frac{b - a}{n}$），并注意有

$$
r (n) = \sum_ {k = 0} ^ {n - 1} \int_ {x _ {k}} ^ {x _ {k + 1}} \left(f (x _ {k + 1}) - f (t)\right) d t,
$$

并应用 II, p.~57 的命题 5）。

c) 给出一个函数 $f$ 的例子，它在 $[a, b]$ 上递增且连续，使得 $nr(n)$ 不趋于 $\frac{b - a}{2} (f(b) - f(a))$（当 $n$ 无限增大时） [取 $f$ 为递增函数的递减序列 $(f_n)$ 的极限，这些递增函数的图象是折线，使得

$$
f _ {n} \left(a + k \frac {b - a}{2 ^ {n}}\right) = f \left(a + k \frac {b - a}{2 ^ {n}}\right) \quad \text { for } \quad 0 \leqslant k \leqslant 2 ^ {n}
$$

且

$$
(b - a) \sum_ {k = 1} ^ {2 ^ {n}} f _ {n} \left(a + k \frac {b - a}{2 ^ {n}}\right) - 2 ^ {n} \int_ {a} ^ {b} f _ {n} (t) d t \geqslant \frac {3}{4} (b - a) \left(f _ {n} (b) - f _ {n} (a)\right) \Biggr ].
$$

## 解答

---
