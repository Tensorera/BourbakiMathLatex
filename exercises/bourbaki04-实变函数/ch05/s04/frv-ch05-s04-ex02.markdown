## 题面

设 $(p_{n})$ 是一个递增的数 > 0 的序列（趋于 $+\infty$ ）。

a) 若比值 $p_n / p_{n-1}$ 当 $n$ 无限增大时趋于 1，证明

$$
\sum_ {k = 1} ^ {n} \frac {p _ {k} - p _ {k - 1}}{p _ {k}} \sim \log p _ {n}
$$

$$
\sum_ {k = 1} ^ {n} p _ {k} ^ {\rho} (p _ {k} - p _ {k - 1}) \sim \frac {1}{\rho + 1} p _ {n} ^ {\rho + 1} \quad \text { for } \rho > - 1
$$

（应用 V, p.~237 的命题 2）。

b) 不对比值 $p_{n}/p_{n-1}$ 作假设，证明通项为 $(p_{n}-p_{n-1})/p_{n}$ 的级数总有无穷和（区分 $p_{n}/p_{n-1}$ 趋于 1 与不趋于 1 两种情形）。

c) 证明对每个 $\rho > 0$ ，通项为 $(p_n - p_{n-1}) / p_n p_{n-1}^\rho$ 的级数收敛（与通项为 $\frac{1}{p_{n-1}^\rho} - \frac{1}{p_n^\rho}$ 的级数比较）。

## 解答

**a)** 记 $r_k=p_k/p_{k-1}$。若 $r_k\to1$，则
$$
\frac{p_k-p_{k-1}}{p_k}\sim\int_{p_{k-1}}^{p_k}\frac{dt}{t},\qquad
p_k^\rho(p_k-p_{k-1})\sim\int_{p_{k-1}}^{p_k}t^\rho\,dt
$$
（相邻相等时两项同为零）。这是因为 $t/p_k\in[1/r_k,1]$。两边可加至 $n$，积分累加给出 $\log(p_n/p_0)$ 和 $(p_n^{\rho+1}-p_0^{\rho+1})/(\rho+1)$，均趋无穷，故有限首项对等价关系无影响。

**b)** 若比值不趋于 $1$，有 $\varepsilon>0$ 使无穷多个 $r_n\ge1+\varepsilon$，这些通项至少为 $\varepsilon/(1+\varepsilon)$，级数发散。另一情形由 a)。

**c)** 对 $s\in[0,1]$ 有 $1-s^\rho\ge \min(1,\rho)(1-s)$，分别由 $s^\rho\le s$ 或均值不等式得出。取 $s=p_{n-1}/p_n$，
$$
\frac{p_n-p_{n-1}}{p_np_{n-1}^{\rho}}
\le\frac{p_{n-1}^{-\rho}-p_n^{-\rho}}{\min(1,\rho)}.
$$
右端望远镜求和即得收敛。

---
