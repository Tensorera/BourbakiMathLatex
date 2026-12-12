## 题面

(a) 设 E 是一个集合，并设 $\mathfrak{F}(\mathbf{E})$ 是 E 的有限子集的集合。证明 $\mathfrak{F}(\mathbf{E})$ 是满足以下条件的最小子集 $\mathfrak{G}$ （$\mathfrak{P}(\mathbf{E})$ 中的子集）：(i) $\phi \in \mathfrak{G}$ ；(ii) 关系 $\mathbf{X} \in \mathfrak{G}$ 和 $x \in \mathbf{E}$ 蕴含

$$
\mathbf {X} \cup \{x \} \in \mathfrak {G}.
$$

(b) 由(a)推出，E的两个有限子集A、B的并集是有限的（考虑E的子集X的集合，使得 $X \cup A$ 是有限的；参见§5，第1号，命题1，推论1）。

(c) 从(a)和(b)推出，对于每个有限集E，集合 $\mathfrak{P}(E)$ 是有限的（考虑E的子集X的集合，使得 $\mathfrak{P}(X)$ 是有限的；参见§5第1号命题1推论4）。

## 解答

**(a)** 空集有限，而在有限集上加一个元素仍有限，所以 $\mathfrak F(E)$ 满足两条。反之，任何满足两条的 $\mathfrak G$ 都包含每个有限集 $\{x_1,\ldots,x_n\}$：从空集起逐次加入 $x_i$ 即可。因此 $\mathfrak F(E)\subseteq\mathfrak G$。

**(b)** 固定有限集 $A$，令 $\mathfrak G=\{X\subseteq E:X\cup A\text{ 有限}\}$。它含空集，且对加一个元素封闭，所以由 (a) 包含所有有限子集。取 $X=B$。

**(c)** 令 $\mathfrak G=\{X\subseteq E:\mathfrak P(X)\text{ 有限}\}$。空集的幂集只有一元。若 $X\in\mathfrak G$，则 $\mathfrak P(X\cup\{x\})$ 为 $\mathfrak P(X)$ 与其在 $Y\mapsto Y\cup\{x\}$ 下的像之并，两个部分均有限，故由 (b) 整个幂集有限。用 (a) 取 $X=E$ 即得。

---
