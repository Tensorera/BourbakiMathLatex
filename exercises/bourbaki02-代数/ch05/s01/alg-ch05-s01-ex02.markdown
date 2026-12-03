## 题面

设 $m, n$ 为满足 $0 \leqslant n \leqslant m$ 的整数。设 $p$ 为一个素数，并设 $m = \alpha_0 + \alpha_1p + \cdots + \alpha_rp^r$ 与 $n = \beta_0 + \beta_1p + \cdots + \beta_rp^r$ 为 $m$ 和 $n$ 在基 $p$ 下的展开式，因而我们有 $0 \leqslant \alpha_i < p$ ， $0 \leqslant \beta_i < p$ （对于 $0 \leqslant i \leqslant r$ ）；假设 $\alpha_r \neq 0$ 。证明 $\binom{m}{n} \equiv 0 (\bmod p)$ ，只要 $\beta_i > \alpha_i$ 对至少一个指标 $i$ 成立。另一方面，如果 $\beta_i \leqslant \alpha_i$ （对于 $0 \leqslant i \leqslant r$ ），则

$$
\binom {m} {n} \equiv \binom {\alpha_ {0}} {\beta_ {0}} \dots \binom {\alpha_ {r}} {\beta_ {r}} \pmod {p}  .
$$

（在 $(\mathbf{Z} / p\mathbf{Z})[\mathbf{X}]$ 中，我们有 $(1 + \mathbf{X})^m = (1 + \mathbf{X})^{\alpha_0}(1 + \mathbf{X}^p)^{\alpha_1}\dots (1 + \mathbf{X}^{p^r})^{\alpha_r})$

## 解答

在 $\mathbb F_p[X]$ 中，$(1+X)^{p^i}=1+X^{p^i}$，故

$$
(1+X)^m=\prod_{i=0}^r(1+X^{p^i})^{\alpha_i}.
$$

右边展开时所出现的指数形如 $\sum_i b_i p^i$，其中 $0\le b_i\le\alpha_i<p$。由 $p$ 进制展开的唯一性，指数等于 $n$ 时必须逐项 $b_i=\beta_i$。若某个 $\beta_i>\alpha_i$，右边无此项，系数为零。否则该项系数是 $\prod_i\binom{\alpha_i}{\beta_i}$。左边的同次系数为 $\binom mn$，即得结论。

---
