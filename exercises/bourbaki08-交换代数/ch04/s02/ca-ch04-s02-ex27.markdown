## 题面

**第 27 题** ¶

设 M 是 A-模，Q 是 M 的 p-准素子模。若 m 是使 $p^{k}M \subset Q$ 的最小整数 k（参见习题 3），则称 Q 的指数为 m；若不存在具有这一性质的整数 k，则称 Q 的指数为无穷。若 Q 的指数有限，也称 Q 是强准素的。

**(a)** 证明：若 $\mathbf{Q} \colon \mathfrak{p} = \mathbf{Q}$ ，则 $\mathbf{Q}$ 的指数为无穷，且存在 $\alpha \in \mathfrak{p}$ 使 $\mathbf{Q} \colon (\alpha)$ 异于 $\mathbf{Q}$ ，是 $\mathfrak{p}$ -准素子模于 $\mathbf{M}$ 之中，且指数为无穷。

\* (b) 给出一个环 A 及一个指数无穷的 p-准素理想 q 的例子，使得 q: p = q（参见 § 1，习题 2）。 *

**(c)** 设 K 是域，A 是多项式环 $K[X_{n}]_{n \in N}$ ，p 是 A 中由诸 $X_{n}$ 生成的素理想，q 是由乘积 $X_{i}X_{j} (i \neq j)$ 与元素 $X_{n}^{n+1}$ 生成的 p-准素理想。证明对所有 $\alpha \in p - q$ ，$q: (\alpha)$ 的指数有限，$q: p \neq q$ ，且 q: p 是指数无穷的 p-准素理想。

**(d)** 设 $\mathbf{Q}$ 是 $p$ -准素子模（在 $\mathbf{M}$ 中），指数有限，为 $e$ 。证明诸 $p^k\mathbf{M}$ （ $k < e$ ）互不相同，且诸子模 $\mathbf{Q}: p^k$ （ $k < e$ ）互不相同。对每个理想 $a$ （$A$ 中的），证明或者 $Q: a = Q$ ，或者 $Q: a$ 是一个 $p$ -准素子模，位于 $M$ 中，异于 $M$ ，且指数 $\leqslant e - 1$ （注意若 $a \subset p$ 则 $p^{e-1}\mathbf{M} \subset Q: a$ ）。

## 解答

记 $L=M/Q$。

**(a)** $Q:\mathfrak p=Q$ 表示 $L$ 没有非零的、被 $\mathfrak p$ 消去的元素。若 $L$ 被 $\mathfrak p$ 的某个幂消去，取最小次数，则前一幂作用的非零像就被 $\mathfrak p$ 消去，矛盾。故指数无穷。取 $\alpha\in\mathfrak p$ 使 $\alpha L\ne0$（否则整个 $L$ 被 $\mathfrak p$ 消去）。$\alpha$ 在 $L$ 上殆幂零，故有非零核，但不是整个 $L$，所以 $Q:(\alpha)$ 严格大于 $Q$、仍为真子模，由第 17 题准素。若它的指数有限，则 $\alpha L$ 被 $\mathfrak p$ 的某个幂消去，同样得到非零的 $\mathfrak p$-零化元，矛盾。

**(b)** 用 §1 第 2 题的 Hahn 赋值环 $A$，以及其中赋值 $>\alpha$ 的理想 $\mathfrak q$。其商有唯一素理想，故 $\mathfrak q$ 为极大素 $\mathfrak p$-准素；每个非零商类都不能被整个 $\mathfrak p$ 消去，故 $\mathfrak q:\mathfrak p=\mathfrak q$，由 (a) 指数无穷。

**(c)** 在 $R=A/\mathfrak q$ 中，每个非标量元的非零部分只用有限个变量，且不同变量的正次项相乘为零。各变量幂零，故极大理想 $\bar{\mathfrak p}$ 的元素均幂零，环只有这一个素理想。对 $0\ne\bar\alpha\in\bar{\mathfrak p}$，若它所用的变量下标至多为 $N$，则 $\bar\alpha\,\bar{\mathfrak p}^{N+1}=0$：所用变量的高幂已零，其他变量的积为零。故 $\mathfrak q:(\alpha)$ 为真准素且指数有限。$\bar{\mathfrak p}$ 的共同零化子由各非零“顶部”幂 $\bar X_n^n$（$n\ge1$）线性生成，可逐变量相乘检查。因此 $\mathfrak q:\mathfrak p$ 严格大于 $\mathfrak q$。它仍真且准素；在除以该零化子后，对任意 $k$ 可选 $n>k$，使 $\bar X_n^k$ 不被除掉，故指数无穷。

**(d)** 若两幂在 $e$ 前相等，乘以后续 $\mathfrak p$ 幂便令该处以后相等，迫使较早的幂已在 $Q$ 内，矛盾。对冒号链同理，相邻相等可反复再取冒号 $\mathfrak p$，迫使较早就等于 $M$，也矛盾。因此均严格。最后若 $\mathfrak a$ 不包含于 $\mathfrak p$，则 $Q:\mathfrak a=Q$。否则 $\mathfrak p^{e-1}M\subseteq Q:\mathfrak a$，若冒号仍是真子模，则由第 17 题它准素且指数至多 $e-1$。原文最后一句漏掉 $Q:\mathfrak a=M$ 的第三种可能，例如 $\mathfrak a=\mathfrak p^e$ 时便如此。

---
