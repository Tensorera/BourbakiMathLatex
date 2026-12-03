## 题面

**第 6 题** ¶

在下列习题中，字母 G 表示一个群。

令 K[G] 为 G 在 K 上的代数，I 为典范同态 K[G] → K 的核（“增广理想”）。于是

$K[G] = K \oplus I$，且 $I$ 以 $g - 1$ 为基，其中 $g \in G - \{e\}$。

**(a)** 若 $n$ 是整数 $\geqslant 0$，令 $I^n$ 表示 $K[G]$ 的第 $n$ 次幂 $I$ 所成的理想。令 $G_n$ 为由满足 $g \in G$ 且 $g - 1 \in I^n$ 的元素组成的集合。证明 $(G_n)$ 是 $G$ 上的整中心滤过。特别地，$G_n \supset C^n G$ 对所有 $n$ 成立。

**(b)** 证明当 $\mathbf{K} = \mathbf{Z}$ 时，映射 $g \mapsto g - 1$ 在取商后定义了从 $\mathrm{G} / (\mathrm{G}, \mathrm{G})$ 到 $\mathrm{I} / \mathrm{I}^2$ 的同构。推出 $\mathrm{G}_2 = \mathrm{C}^2\mathrm{G}.\dagger$

**(c)** 设 K 是特征为零的域且 G 有限。证明 $I^{n} = I$ 对所有 $n \geqslant 1$ 成立。

**(d)** 设 K 是特征为 p > 0 的域且 G 是 p-群。证明当 n 充分大时 $I^{n}\{0\}$。（首先利用代数第一章 §6 第 5 号命题 11 证明每个单 K[G]-模都同构于 K；推出 I 是 K[G] 的根基，因而是幂零的，因为 K[G] 在 K 上有限秩。）

**(e)** 设 K = Z，且 G 具有如下性质：对每个 $g \in G$，若 $g \neq 1$，则存在素数 p、一个 p-群 P 以及同态 $f: G \to P$，使得 $f(g) \neq e$。证明在此情形下 $\bigcap_{n} I^{n} = \{0\}$。（立即将其归结为 G = P 的情形。将 (d) 应用于域 $F_{p}$，可知存在 m 使 $I^{m} \subset p$。$Z[G]$，而 I 是 Z[G] 中的直因子，所以这意味着 $I^{m} \subset pI$，从而 $\bigcap_{n} I^{mn} \subset \bigcap_{n} p^{n}I$；后者为 0，因为 I 是有限生成的 Abel 群。）

## 解答

---
