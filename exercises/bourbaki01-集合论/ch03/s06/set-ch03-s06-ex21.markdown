## 题面

一个无限基数 $\mathfrak{a}$ 被称为支配的，如果对于每一对基数 $\mathfrak{m} < \mathfrak{a}$ , $\mathfrak{n} < \mathfrak{a}$ ，我们有 $\mathfrak{m}^{\mathfrak{n}} < \mathfrak{a}$ .

(a) 要使 $\mathfrak{a}$ 成为支配基数，只需 $2^{\mathfrak{m}} < \mathfrak{a}$ （对每个基数 $\mathfrak{m} < \mathfrak{a}$ ）.

(b) 归纳地定义一个由基数组成的序列 $(\mathfrak{a}_n)$ 如下： $\mathfrak{a}_0 = \aleph_0$ , $\mathfrak{a}_{n+1} = 2^{\mathfrak{a}_n}$ 。证明该和 $\mathfrak{b}$ ——即序列 $(\mathfrak{a}_n)$ 之和——是一个支配基数。 $\aleph_0$ 和 $\mathfrak{b}$ 是两个最小的支配基数。

(c) 证明 $\mathfrak{b}^{\aleph_0} = \aleph_0^{\mathfrak{b}} = 2^{\mathfrak{b}}$ (注意： $2^{\mathfrak{b}} \leqslant \mathfrak{b}^{\aleph_0}$ ）。由此得出 $\mathfrak{b}^{\aleph_0} = (2^{\mathfrak{b}})^{\mathfrak{b}}$ ，尽管 $\mathfrak{b} < 2^{\mathfrak{b}}$ 并且 $\aleph_0 < \mathfrak{b}$ .

## 解答

**(a)** 若 $\mathfrak a=\aleph_0$，较小基数都有限，结论直接成立。若 $\mathfrak a>\aleph_0$，给 $\mathfrak m,\mathfrak n<\mathfrak a$ 取无限 $\kappa=\max(\mathfrak m,\mathfrak n,\aleph_0)<\mathfrak a$。则 $\mathfrak m^{\mathfrak n}\le(2^\kappa)^\kappa=2^\kappa<\mathfrak a$。反过来，由定义在底数取 $2$ 可知题中的充分条件也是必要的。

**(b)** 由 Cantor 定理，$(\mathfrak a_n)$ 严格增加，其基数和等于上确界 $\mathfrak b$。对每个 $\mu<\mathfrak b$，取 $n$ 使 $\mu\le\mathfrak a_n$，则 $2^\mu\le\mathfrak a_{n+1}<\mathfrak b$，故 $\mathfrak b$ 支配。$\aleph_0$ 显然支配；任何大于 $\aleph_0$ 的支配基数必须逐次大于所有 $\mathfrak a_n$，因而至少为 $\mathfrak b$。所以这确为两个最小者。

**(c)** 指数与基数和相容，故 $2^{\mathfrak b}=\prod_n2^{\mathfrak a_n}=\prod_n\mathfrak a_{n+1}\le\mathfrak b^{\aleph_0}$。反向由 $\mathfrak b^{\aleph_0}\le(2^{\mathfrak b})^{\aleph_0}=2^{\mathfrak b}$。同样 $2^{\mathfrak b}\le\aleph_0^{\mathfrak b}\le(2^{\mathfrak b})^{\mathfrak b}=2^{\mathfrak b}$。这些等式给出题末的等式，而 $\mathfrak b<2^{\mathfrak b}$ 与 $\aleph_0<\mathfrak b$ 都严格。

---
