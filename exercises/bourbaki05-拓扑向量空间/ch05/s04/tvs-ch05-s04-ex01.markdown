## 题面

设 E 与 F 是两个满足第一可数公理的无穷维希尔伯特空间，$(a_{n})$ 是 E 的一个标准正交基，$(b_{n})$ 是 F 的一个标准正交基。

**a)** 设 u 是从 E 到 F 中的连续线性映射；设 $u(a_{n}) = \sum_{m} \alpha_{mn} b_{m}$。证明

$$
\sum_ {n} | \alpha_ {m n} | ^ {2} \leqslant \| u \| ^ {2}
$$

$$
\sum_ {m} | \alpha_ {m n} | ^ {2} \leqslant \| u \| ^ {2}
$$

对每个 $m$ 与 $n$ 成立。

**b)** 给出一个二重序列 $(\alpha_{mn})$ 的例子，使得 $\sum_{m} |\alpha_{mn}|^{2} \leqslant 1$ 对所有 $n$ 成立，且 $\sum_{n} |\alpha_{mn}|^{2} \leqslant 1$ 对所有 $m$ 成立，但不存在任何从 E 到 F 中的连续线性映射 $u$，使得 $\langle u(a_n)|b_m\rangle = \alpha_{mn}$ 对每对整数 $(m, n)$ 成立。（证明：若 I $\subset$ N 是由 $p$ 个整数组成的集，且 V $_p$（相应地 W $_p$）是 E（相应地 F）中由 $a_n$（相应地 $b_n$，均满足 $n \in I$）生成的子空间，则存在一个线性映射 $u_p$（从 V $_p$ 到 W $_p$ 上的），使得 $\langle u_p(a_n)|b_m\rangle = \frac{1}{\sqrt{p}}$ 对 $m \in I$ 与 $n \in I$ 成立，且 $\|u_p\| \geqslant \sqrt{p}$。）

## 解答

**a)** 第 $n$ 列的平方和为 $\|u a_n\|^2$，第 $m$ 行的平方和为 $\|u^*b_m\|^2$，由 Parseval 得两界。

**b)** 把指标分成大小 $p$ 无界的有限块。在同块大小 $p$ 的全部矩阵格上置 $1/\sqrt p$，不同块的条目为零。每行每列的平方和为 $1$。该块的常坐标单位向量被送到模长 $\sqrt p$ 的常坐标向量，故任何实现它的算子范数至少为所有这些 $\sqrt p$，不可能有界。

---
