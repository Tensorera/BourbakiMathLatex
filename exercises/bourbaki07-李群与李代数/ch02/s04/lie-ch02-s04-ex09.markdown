## 题面

**第 9 题**

在下列习题中，字母 G 表示一个群。

给 G 赋予滤过 $(C^{n}G)$。

**(a)** 证明 $\operatorname{gr}(\mathbf{G})$ 中由 $\operatorname{gr}_2(\mathbf{G})$ 生成的理想是 $\sum_{q\geqslant 2}\operatorname{gr}_q(\mathbf{G})$。

**(b)** 令 $(x_{i})_{i\in I}$ 是 $G$ 的生成族，并令 $m\geqslant 1$。假设对所有 $(i,j)\in \mathrm{I}^2$，都有 $(x_i,x_j)^m\in \mathrm{C}^3\mathrm{G}$。证明对所有 $q\geqslant 2$ 及所有 $u\in \mathrm{C}^q\mathrm{G}$，都有 $u^{m}\in \mathrm{C}^{q + 1}\mathrm{G}$（使用 $(a)$）。

## 解答

**(a)** 下中心列的关联分次李代数由一次项生成，且每个次数 $q\ge2$ 的元素可写成右嵌套的 $q$ 个一次元素的括号之和。每个这样的括号的最内层在次数二，故属于由次数二项生成的理想。反向，因为括号次数相加，该理想中的次数都至少二。

**(b)** $x_i$ 的像生成一次项，因此其两两括号生成二次项。题设说这些括号被 $m$ 消灭。由李括号的整数双线性，凡由这些二次项生成的理想也被 $m$ 消灭。由 (a)，对所有 $q\ge2$，$m\,\operatorname{gr}_q(G)=0$。把这一式提升到 $u\in C^qG$，恰得 $u^m\in C^{q+1}G$。

---
