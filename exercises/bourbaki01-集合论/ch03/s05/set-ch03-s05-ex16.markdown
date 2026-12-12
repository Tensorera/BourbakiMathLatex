## 题面

设 E 是一个具有 n 个元素的有限集合，设 D 是 $\mathfrak{P}(\mathrm{E})$ 的一个非空子集，并且让 $\lambda$ ，k，l 为三个整数 $\geqslant 1$ 且满足以下性质：(i) 若 A，B 是 D 的不同元素，则 Card $(\mathrm{A} \cap \mathrm{B}) = \lambda$ ； (ii) 对于每个 $A \in D$ , Card $(\mathrm{A}) \leqslant k$ ； （iii） 对于每个 $x \in E$ ， x 所属的 D 的元素个数等于 l。证明

$$
n (\lambda - 1) \leqslant k (k - 1),
$$

并证明：如果 $n(\lambda - 1) = k(k - 1)$ ，那么 $\lambda = k$ 且 $\operatorname{Card}(\mathfrak{D}) = n$ . （给定 $a \in E$ ，令 $\mathfrak{L}$ 为所有集合 $A - \{a\}$ （其中 $A \in \mathfrak{D}$ 且 $a \in A$ ）所成的集合，并令 $\mathfrak{C}$ 为所有 $A \in \mathfrak{D}$ （满足 $a \notin A$ ）所成的集合。把习题15的结果应用于 $\mathfrak{L}$ 和 $\mathfrak{C}$ .)

## 解答

若 $|\mathfrak D|=1$，题面的交条件没有任何限制，结论按字面不成立。例如 $E=\{a,b\}$、$\mathfrak D=\{E\}$、$l=1,k=2$。取 $\lambda=3$ 时不等式为假；取 $\lambda=2$ 时等号成立，但 $|\mathfrak D|=1\ne2=n$。

对非平凡情形 $b=|\mathfrak D|\ge2$，相交条件与次数均匀给出 $l\ge2$。对任意 $A\in\mathfrak D$，按 $x\in A$ 计算与其他各块相交的总点数：
\[
(b-1)\lambda=(l-1)|A|.
\]
故所有块有同一大小 $s$，且因不同块不相等，$\lambda<s\le k$。再计关联点得 $bs=nl$。代入前式可得
\[
n\lambda=s^2-\frac{s(s-\lambda)}l<s^2.
\]
若 $\lambda>1$，因此
\[
n(\lambda-1)<s^2\frac{\lambda-1}{\lambda}<s(s-1)\le k(k-1).
\]
若 $\lambda=1$，因 $k\ge s\ge2$，结论亦严格成立。因此在 $b\ge2$ 的正确范围内根本不会取等。若允许单块另作讨论，当 $n>0$ 该块必为 $E$ 且 $l=1$，题求条件就原样化为数值不等式 $n(\lambda-1)\le k(k-1)$，并无强制的交数限制。

---
