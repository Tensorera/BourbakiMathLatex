## 题面

称基数 $\mathfrak{c}$ 为 Ulam 基数（或 Ulam 型的），如果每个具有基数 $\mathfrak{c}$ 的集合上的负担都是原子的。证明每个可数基数都是 Ulam 型的；若 $\mathfrak{c}$ 是 Ulam 基数，则每个基数 $\mathfrak{c}' \leqslant \mathfrak{c}$ 也是 Ulam 基数；并且若 $(\mathfrak{c}_i)_{i \in I}$ 是一族 Ulam 基数，且 $\operatorname{Card}(I)$ 是 Ulam 型的，则基数 $\sum_{i \in I} \mathfrak{c}_i$ 是 Ulam 型的。最后，

最小不可数基数是 Ulam 型的（cf. Exer. 10）。

## 解答

在可数集上按单点作可数不交分解，故任何负担都是各点质量之和。若 $\mathfrak c'\le\mathfrak c$ 且 $\mathfrak c$ 为 Ulam 型，将基数 $\mathfrak c'$ 的集合嵌入基数 $\mathfrak c$ 的集合，并依习题 9(b) 将负担向外延零。延拓是原子的，故原负担也是。

设 $X=\coprod_{i\in I}X_i$ 且 $|X_i|=\mathfrak c_i$。对任何负担 $m$ 和 $A\subset X$，由习题 9(c) 应用于 $(A\cap X_i)_i$，并因 $m$ 在每个 $X_i$ 的限制原子，得
$$
m(A)=\sum_{i\in I}m(A\cap X_i)=\sum_{i\in I}\sum_{x\in A\cap X_i}m(\{x\})=\sum_{x\in A}m(\{x\}).
$$
最后，取 $X=\omega_1+1$（最大元为 $\omega_1$）。其严格较小基数有最大者 $\aleph_0$，每个最大元以前的初段至多可数，且在 $\omega$ 处已有可数无穷初段。已证可数基数为 Ulam 型，故习题 10 适用，得 $\aleph_1$ 为 Ulam 型。

---
