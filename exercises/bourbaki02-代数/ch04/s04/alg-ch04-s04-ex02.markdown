## 题面

设 $a_1, a_2, \ldots, a_p$ 为整数 $> 0$ ；用 $\alpha_n$ 表示满足方程的有限序列 $(x_i)_{1 \leqslant i \leqslant p}$ （由整数 $\geqslant 0$ 组成）的个数

$$
a _ {1} x _ {1} + a _ {2} x _ {2} + \dots + a _ {p} x _ {p} = n.
$$

证明形式幂级数 $\sum_{n=0}^{\infty} \alpha_n X^n$ （在 $\mathbf{Q}$ 上）是有理分式

$$
\frac {1}{(1 - \mathrm{X} ^ {a _ {1}}) (1 - \mathrm{X} ^ {a _ {2}}) \dots (1 - \mathrm{X} ^ {a _ {p}})}.
$$

## 解答

形式等比级数给出 $(1-X^{a_i})^{-1}=\sum_{x_i\ge0}X^{a_ix_i}$。由于 $a_i>0$，对固定的 $n$，各 $x_i$ 只需取 $0\le x_i\le n/a_i$。因此
$$
[X^n]\prod_{i=1}^p\frac{1}{1-X^{a_i}}
=\sum_{\substack{x_1,\ldots,x_p\ge0\\\sum_i a_ix_i=n}}1=\alpha_n.
$$
两边各次系数相同，故为同一个形式幂级数。

---
