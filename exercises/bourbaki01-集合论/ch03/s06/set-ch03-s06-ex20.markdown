## 题面

(a) 对于基数 $\mathfrak{a}$ 要成为正则的（练习17），必要条件是对于每个基数 $\mathfrak{b} \neq 0$ 我们应当有

$$
a ^ {b} = a. \sum_ {m <   a} m ^ {b}.
$$

（利用习题19，并分别考虑情形（i） $\mathfrak{b}$ 是有限的，（ii） $\aleph_0 \leqslant \mathfrak{b} < \mathfrak{a}$ ，(iii) $\mathfrak{b} \geqslant \mathfrak{a}$ ；同时利用§3的习题3。）广义连续统假设蕴含上述条件也是充分的。

(b) 证明，如果一个基数 $\mathfrak{a}$ 满足 $\mathfrak{a}^{\mathfrak{m}} = \mathfrak{a}$ 对于每一个基数 $\mathfrak{m}$ （满足 $0 < \mathfrak{m} < \mathfrak{a}$ ），那么 $\mathfrak{a}$ 是正则的（利用§3的习题3）。

(c) 证明：对于每一个正则基数 a 和每一个基数 m，若 0 < m < a，我们有 $a = a^{m}$ ''这一断言等价于广义连续统假设（利用（a））。

## 解答

**(a)** 以下基数 $\mathfrak a$ 为无限，记为 $\kappa$。若 $\kappa$ 正则且 $0<\mathfrak b<\kappa$，所有 $\mathfrak b\to\kappa$ 的映射都具有有界值域，故总数至多 $\kappa\sum_{m<\kappa}m^{\mathfrak b}$：先选序数上界，再在其内取值。反向，$\kappa^\mathfrak b$ 同时不小于 $\kappa$ 及每一项 $m^{\mathfrak b}$，而指标集至多 $\kappa$，故不小于右端。若 $\mathfrak b\ge\kappa$，左边为 $2^\mathfrak b$，右边由 $m=2$ 的一项已达到该值，其余至多该值且共有至多 $\kappa$ 项，故同样成立。

假设广义连续统假设，若 $\kappa$ 奇异，取 $\mathfrak b=\operatorname{cf}\kappa<\kappa$。对每个 $m<\kappa$，取无限 $\nu=\max(m,\mathfrak b,\aleph_0)<\kappa$，则 $m^\mathfrak b\le2^\nu=\nu^+<\kappa$（奇异无限基数不是后继）。右边至多 $\kappa$，左边却由第 19 题 (b) 大于 $\kappa$。所以在广义连续统假设下该条件也充分。

**(b)** 若 $\kappa$ 奇异，取 $0<\mu=\operatorname{cf}\kappa<\kappa$，第 19 题 (b) 给 $\kappa^\mu>\kappa$。取逆否即所求。

**(c)** 假设广义连续统假设。若 $\kappa>\aleph_0$ 正则且 $0<\mu<\kappa$，对任意 $m<\kappa$ 取 $\nu=\max(m,\mu,\aleph_0)<\kappa$，则 $m^\mu\le 2^\nu=\nu^+\le\kappa$。用 (a) 得 $\kappa^\mu=\kappa$。$\kappa=\aleph_0$ 时 $\mu$ 为正有限数，等式直接成立。反之，假设题中命题成立。对任意无限 $\lambda$，其后继 $\lambda^+$ 正则，取指数 $\lambda$ 得 $2^\lambda\le(\lambda^+)^\lambda=\lambda^+$。Cantor 定理给反向不等式，故 $2^\lambda=\lambda^+$ 对每个无限 $\lambda$ 成立，即广义连续统假设。

---
