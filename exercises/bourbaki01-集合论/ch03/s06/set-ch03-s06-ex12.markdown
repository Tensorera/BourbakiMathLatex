## 题面

(a) 证明：对于每个序数 $\alpha$ 以及每个序数 $\gamma > 1$ ，存在两个有限的序数序列 $(\lambda_i)$ 与 $(\mu_i)$ ( $1 \leqslant i \leqslant k$ ) 使得

$$
\alpha = \gamma^ {\lambda_ {1}} \mu_ {1} + \gamma^ {\lambda_ {2}} \mu_ {2} + \dots + \gamma^ {\lambda_ {k}} \mu_ {k},
$$

其中 $0 < \mu_i < \gamma$ （对每个 $i$ ），且 $\lambda_i > \lambda_{i+1}$ （对 $1 \leqslant i \leqslant k - 1$ ；利用第2节习题18(d)和第4节习题3）。此外，序列 $(\lambda_i)$ , $(\mu_i)$ 由这些条件唯一确定。特别地，存在唯一的有限递减序列 $(\beta_j)_{1 \leqslant j \leqslant m}$ 使得

$$
\alpha = \omega^ {\beta_ {1}} + \omega^ {\beta_ {2}} + \dots + \omega^ {\beta_ {m}}.
$$

让 $\varphi(\alpha)$ 表示此分解中最大的序数 $\omega^{\beta_1}$ 。

(b) 对于每个整数n，令 $f(n) \leqslant n!$ 为形如 $\alpha_{\sigma(1)} + \alpha_{\sigma(2)} + \cdots + \alpha_{\sigma(n)}$ 的序数所成集合元素个数的最大值，其中 $(\alpha_i)_{1 \leqslant i \leqslant n}$ 是n个序数的任意序列，且 $\sigma$ 遍历区间 [1, n]. 证明

$$
f (n) = \sup _ {1 \leqslant k \leqslant n - 1} (k. 2 ^ {k - 1} + 1) f (n - k).\tag{1}
$$

（首先考虑所有 $\varphi(\alpha_i)$ 相等的情形，并证明所需形式的不同序数的最大可能个数等于 $n$ ，利用§2中习题16(a)。然后对序数 $\alpha_i$ ——即那些 $\varphi(\alpha_i)$ 在序数集合 $\varphi(\alpha_j)$ ( $1 \leqslant j \leqslant n$ )中取最小可能值者——的个数进行归纳。从(1)推出，对于 $n \geqslant 20$ 我们拥有 $f(n) = 81f(n - 5)$ .

(c) 证明 $n!$ 个序数 $(\omega + \sigma(1)) (\omega + \sigma(2)) \ldots (\omega + \sigma(n))$ （其中 $\sigma$ 遍历 $[1, n]$ 的所有排列所成的集合）都是不同的。

## 解答

---
