## 题面

设 $f(z) = z^n + a_1z^{n-1} + \cdots + a_{n-1}z + a_n$ 是一个 $n$ 次复系数多项式，并令 $f(z) = \prod_{i=1}^{n}(z - z_i)$ 。令 $r_0 = \sup_i |z_i|$ 。

a) 证明：若实数 $r > 0$ 满足

$$
r ^ {n} \leqslant | a _ {1} | r ^ {n - 1} + | a _ {2} | r ^ {n - 2} + \dots + | a _ {n - 1} | r + | a _ {n} |,
$$

则 $r_0 \leqslant r$ ，并由此推出

$$
r _ {0} \leqslant \sup \left(\mathrm{I}, \sum_ {k = 1} ^ {n} | a _ {k} |\right).
$$

b) 设 $(\lambda_i)_{1 \leqslant i \leqslant n}$ 是由 $n$ 个 $>0$ 的实数组成的有限序列，且满足 $\sum_{i=1}^{n} \lambda_i^{-1} = 1$ 。证明 $r_0 \leqslant \sup_k (\lambda_k |a_k|)^{1/k}$ [利用 $a$] 。

c) 由 $a$ ) 推出：若诸系数 $a_i$ 都不为零，则

$$
r _ {0} \leqslant \sup \left(2 | a _ {1} |, 2 \left| \frac {a _ {2}}{a _ {1}} \right|, \dots , 2 \left| \frac {a _ {n - 1}}{a _ {n - 2}} \right|, \left| \frac {a _ {n}}{a _ {n - 1}} \right|\right).
$$

d) 由 a) 推出

$$
r _ {0} \leqslant | a _ {1} - 1 | + | a _ {2} - a _ {1} | + \dots + | a _ {n - 1} - a _ {n} | + | a _ {n} |
$$

[考虑多项式 $(z - 1)f(z)]$ 。由此证明：若诸 $a_i$ 都是实数且 $>0$ ，则

$$
r _ {0} \leqslant \sup \left(a _ {1}, \frac {a _ {2}}{a _ {1}}, \dots , \frac {a _ {n - 1}}{a _ {n - 2}}, \frac {a _ {n}}{a _ {n - 1}}\right).
$$

## 解答

**(a)** 原式不等号应反向。例如 $f(z)=z-2$、$r=1$ 满足题面的不等式，却有 $r_0=2$。正确的充分条件是 $\sum_{k=1}^n|a_k|r^{-k}\le1$。事实上，根 $z\ne0$ 满足 $1\le\sum_k|a_k||z|^{-k}$。若 $|z|>r$ 且至少一个系数非零，则右边严格小于 $\sum_k|a_k|r^{-k}\le1$，矛盾；全部系数为零时根都为零。取 $r=\max(1,\sum_k|a_k|)$，因为 $r^{-k}\le r^{-1}$，即得第一上界。

**(b)** 令 $R=\max_k(\lambda_k|a_k|)^{1/k}$。若 $R=0$ 则结论显然，否则对每一项 $|a_k|R^{-k}\le1/\lambda_k$。求和得 $\le1$，用 (a) 修正版。

**(c)** 用 $a_0=1$，令 $R$ 为题给最大值，最后一项是不带因子 $2$ 的 $|a_n/a_{n-1}|$。对 $k<n$ 有 $|a_k|\le(R/2)^k$，最后有 $|a_n|\le R(R/2)^{n-1}$。因此
\[
\sum_{k=1}^n |a_k|R^{-k}\le \sum_{k=1}^{n-1}2^{-k}+2^{-(n-1)}=1.
\]
从而 $r_0\le R$，$n=1$ 时只保留最后一项。

**(d)** $(z-1)f(z)$ 的非首项系数是 $a_k-a_{k-1}$（$1\le k\le n$）及 $-a_n$。其绝对值和 $S$ 至少为 $1$，因为这些系数本身相加为 $-1$，所以 (a) 给 $r_0\le S$。若 $a_k>0$，令 $R=\max_{1\le k\le n}a_k/a_{k-1}$。对 $R^{-n}f(Rw)$，新系数 $b_k=a_k/R^k$ 自 $b_0=1$ 递减且非负。其差的绝对值和加末项为 $\sum_{k=1}^n(b_{k-1}-b_k)+b_n=1$，故该多项式所有根模至多 $1$，即原根模至多 $R$。

---
