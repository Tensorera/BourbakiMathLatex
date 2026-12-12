## 题面

**第 32 题**

若环 $\mathbf{A}$ 是局部环且其极大理想 $\mathfrak{m}$ 是幂零理想 (*)，则称它为准素环。$\mathbf{A}$ 中含于 $\mathfrak{m}$ 的每个理想这时都是 $\mathfrak{m}$ -准素的于 $\mathbf{A}$ 之中。

**(a)** 设 A 是强 Lasker 准素环，于是特别地其极大理想 m 是幂零的。证明：若 a, b 是含于 m 的两个理想，则必有 a: b ≠ a（用习题 30 (b)）。

**(b)** 准素 Noether 环是 Artin 环。由此推出：对 Noether 环 A 上的每个有限生成模 M 及 M 的每个 p-准素子模 N，存在整数 m，使得 M/N 的子模的每个严格递减序列 $(\mathrm{M}_{i}/\mathrm{N})_{0\leqslant i\leqslant k}$ （其中诸 $M_{i}$ 是 p-准素的）长度 $k\leqslant m$ （考虑 $A_{p}$ -模 $M_{p}$ ，并注意 $M_{p}/N_{p}$ 被 $pA_{p}$ 的一个幂所零化）。

**(c)** 证明一个 Artin 环 A，若其中每个素理想 $\neq\{0\}$ 都是极大的，则它是有限多个准素环的直合成。

## 解答

**(a)** 在这类局部环中，任一真理想 $\mathfrak a$ 本身 $\mathfrak m$-准素；强 Lasker 性使它强准素（第 28 题）。若 $\mathfrak b\subseteq\mathfrak m$，第 30 题 (b) 的逆向断言不能满足 $\mathfrak a:\mathfrak b=\mathfrak a$，所以二者不同。特别，取 $\mathfrak a=0$ 可知 $\mathfrak m$ 有统一幂为零。

**(b)** Noether 准素局部环的极大理想有限生成且由幂零元组成，故幂零。其幂滤过各层为剩余域上的有限维空间，所以环有有限长度，为 Artin 环。给定 $M,N$，$M_\mathfrak p/N_\mathfrak p$ 有限生成且被 $(\mathfrak pA_\mathfrak p)$ 的某个幂零化，因此是某个上述 Artin 商环上的有限长度模。每个 $M_i$ 是 $\mathfrak p$-准素的，故已关于 $\mathfrak p$ 饱和，局部化再收缩恢复它，严格下降不会消失。因此链长至多为 $M_\mathfrak p/N_\mathfrak p$ 的长度。

**(c)** 交换 Artin 环只有有限个极大理想，且其 Jacobson 根幂零，所有素理想都是极大理想。取这些极大理想的一致足够高的幂，其积等于交且为零。中国剩余定理把 $A$ 写为相应局部商的有限直积，各商的极大理想幂零，正是所求准素环。

---
