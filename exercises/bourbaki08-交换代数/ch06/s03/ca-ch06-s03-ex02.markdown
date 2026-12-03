## 题面

**第 2 题**

设 $\Gamma$ 为全序群，$k$ 为域。

**(a)** 设 A、B 是 $\Gamma$ 的两个子集，按诱导序良序；证明集合 $A + B$ 是良序的，并且对于每个 $\gamma \in A + B$，满足 $(\alpha, \beta) \in A \times B$ 且 $\alpha + \beta = \gamma$ 的有序对的集合是有限的。（为证明第一个断言，反证：否则可以定义严格递减序列 $(\gamma_n)$，其各项属于 $A + B$，使 $\gamma_n = \alpha_n + \beta_n$，其中 $\alpha_n \in A$、$\beta_n \in B$，序列 $(\alpha_n)$ 严格递增而序列 $(\beta_n)$ 严格递减；使用《集合论》第三章 § 4 习题 3 得出结论。）

**(b)** 设 $S(\Gamma, k)$ 为下述族的集合：$x = (x_{\alpha})_{\alpha \in \Gamma}$，满足 $x_{\alpha} \in k$ 对所有 $\alpha \in \Gamma$ 成立，且集合 $\alpha$（满足 $x_{\alpha} \neq 0$）是 $\Gamma$ 的良序子集。证明 $S(\Gamma, k)$ 是 $k^{\Gamma}$ 的加法子群；此外，若 $x = (x_{\alpha}), y = (y_{\alpha})$ 是 $S(\Gamma, k)$ 中的两个元素，则集合 $C$ 由 $\alpha + \beta$ 组成，其中有序对 $(\alpha, \beta)$ 满足 $x_{\alpha} \neq 0$ 且 $y_{\beta} \neq 0$；由 (a)，它是良序的，并且对每个 $\gamma \in C$，元素 $z_{\gamma} = \sum_{\alpha + \beta = \gamma} x_{\alpha} y_{\beta}$ 在 $k$ 中有定义；若置 $z_{\alpha} = 0$ 对 $\alpha \notin C$，则元素 $z = (z_{\alpha}) \in k^{\Gamma}$ 属于 $S(\Gamma, k)$；将其记为 $xy$。证明在乘积群 $k^{\Gamma}$ 上赋予上述乘法和加法后，集合 $S(\Gamma, k)$ 是域；此外，对于 $x = (x_{\alpha}) \neq 0$ 属于 $S(\Gamma, k)$ 的任意元素，令 $\lambda$ 为 $\alpha \in \Gamma$ 中使 $x_{\alpha} \neq 0$ 的最小者；若记 $v(x) = \lambda$（并令 $v(0) = +\infty$），证明 $v$ 是 $S(\Gamma, k)$ 上的赋值，剩余域为 $k$，值群为 $\Gamma$。称 $v$ 为域 $S(\Gamma, k)$ 上的典范赋值。域 $k$ 典范地识别为 $S(\Gamma, k)$ 的一个子域。对所有 $\alpha \in \Gamma$，令 $u_{\alpha}$ 表示元素 $(x_{\lambda})_{\lambda \in \Gamma}$，满足 $x_{\alpha} = 1, x_{\lambda} = 0$ 对 $\lambda \neq \alpha$；于是，对每个非零 $z \in S(\Gamma, k)$，存在唯一的有序对 $(t, \alpha) \in k \times \Gamma$，使 $v(z) = \alpha$ 且 $v(z - tu_{\alpha}) > \alpha$。称 $tu_{\alpha}$ 为 $z$ 的主导项。

## 解答

---
