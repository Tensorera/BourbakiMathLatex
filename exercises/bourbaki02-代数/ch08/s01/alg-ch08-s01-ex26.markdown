## 题面

设 K 是交换域，A 是多项式环 K[T]，$\sigma$ 是环 A 的自同态 $\mathrm{P(T)}\mapsto\mathrm{P(T^{2})}$ 。环 $A[X]_{\sigma}$ 不是左诺特的，尽管环 A 是诺特的。

## 解答

令 $R=K[T][X]_\sigma$，考虑 $I_n=\sum_{j=0}^n R(TX^j)$。在 $I_n$ 的任一元素中，$X^{n+1}$ 的系数必被 $T^2$ 整除：对第 $j$ 个生成元，由左乘项 $bX^r$ 贡献次数 $n+1$ 时，$r=n+1-j\ge1$，系数为 $b\sigma^r(T)=bT^{2^r}$。因此 $TX^{n+1}\notin I_n$，各 $I_n$ 严格递增，尽管 $K[T]$ 是诺特环。

---
