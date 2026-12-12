## 题面

**第 12 题** ¶

设 K 为交换域，A 为任意无限族不定元上的多项式环 $K[X_{i}]_{i\in I}$，m 为 A 中由 $X_{i}$ 生成的（极大）理想。若令 $A_{i}=A/m^{i+1}$，则 $A_{i}$ 以及当 $h_{ij}:A/m^{j+1}\to A/m^{i+1}$ 时的典范同态 $i\leqslant j$ 满足命题

14；环 $\lim A_{i}$ 是完备化 $\hat{A}$（关于 m-进拓扑的 $A$），且典范同态 $\hat{A} \to A_{i}$ 的核等于 $(m^{i})^{\wedge}$，即 $m^{i}$ 在 $\hat{A}$ 中的闭包。

**(a)** 证明 $\hat{\mathbf{A}}$ 被典范地识别为关于 $\mathbf{X}_{\iota}$ 的形式幂级数环，其中每个幂级数在给定次数下只有有限项（代数，第 IV 章，第 5 节，习题 1）。

**(b)** 从现在起取 $\mathbf{I} = \mathbf{N}$。证明 $\hat{\mathfrak{m}} \neq \hat{\mathbf{A}}. \mathfrak{m}$（考察形式幂级数 $\sum_{n=1}^{\infty} \mathbf{X}_n^n$）。

**(c)** 设 K 为有限域。证明 $(\hat{\mathfrak{m}})^{2} \neq (\mathfrak{m}^{2})^{\bullet}$。（先证明如下结果：对每个整数 k > 0，存在整数 $n_{k}$，并且对每个整数 $n \geqslant n_{k}$，存在一个以 K 为系数、在 $F_{n}$ 个不定元中次数为 n 的齐次多项式 $n^{2}$，使得 $F_{n}$ 不可能是形如 $P_{1}Q_{1} + \cdots + P_{k}Q_{k}$ 的任一多项式的 n 次项之和，其中 $P_{i}$ 和 $Q_{i}$ 是同一组 $n^{2}$ 个不定元中的无常数项多项式。）

推出 $\hat{A}$ 关于 $\hat{m}$-进拓扑不是完备的。

## 解答

**(a)** 在模 $\mathfrak m^{i+1}$ 的商中，一个元素恰是次数 $0,\ldots,i$ 的有限项多项式；相容性固定每个次数的齐次部分。因此逆极限正是题定的级数，乘法按次数作有限卷积。同时，$\hat A\to A/\mathfrak m^{i+1}$ 的核按此下标是 $\overline{\mathfrak m^{i+1}}$，即次数至少为 $i+1$ 的级数。

**(b)** $S=\sum_{n\ge1}X_n^n$ 属于 $\hat{\mathfrak m}=\overline{\mathfrak m}$。若 $S\in\hat A\mathfrak m$，其某个有限表示只需使用有限个生成变量 $X_i$，因为 $\mathfrak m$ 由各变量生成。将这些变量置零，$S$ 仍有无穷多个非零项，矛盾。

**(c)** 若 $|K|=q$ 且有 $N=n^2$ 个变量，次数 $n$ 齐次空间的维数为 $D=\binom{N+n-1}{n}$。乘积的 $n$ 次项由各因子的次数 $1,\ldots,n-1$ 决定，这些低次项合计维数 $S=\binom{N+n-1}{n-1}-1$。$k$ 个乘积之和因而至多能给出 $q^{2kS}$ 种 $n$ 次项，而 $D=n(S+1)$。取 $n>2k$ 就小于全部的 $q^D$ 种，得到题定的 $F_n$。

把变量分成互不相交的有限块，第 $n$ 块有 $n^2$ 个变量。对 $n\ge3$ 可在第 $n$ 块选 $F_n$，令其不能由 $\lfloor(n-1)/2\rfloor$ 个乘积得到。级数 $F=\sum_{n\ge3}F_n$ 属于 $\overline{\mathfrak m^2}$。若它是 $k$ 个 $\hat{\mathfrak m}$ 中元素的乘积之和，只保留第 $n$ 块变量并取 $n$ 次项，即违背足够大的 $n$ 的构造。故 $F\notin(\hat{\mathfrak m})^2$。

部分和关于 $\hat{\mathfrak m}$-进拓扑 Cauchy，因为每个齐次多项式 $F_n$ 属于 $(\hat{\mathfrak m})^n$。若存在极限，它也必须是较粗的次数拓扑下的极限 $F$。但所有部分和在 $\hat{\mathfrak m}$-进开闭理想 $(\hat{\mathfrak m})^2$ 内，$F$ 不在其中，矛盾。

---
