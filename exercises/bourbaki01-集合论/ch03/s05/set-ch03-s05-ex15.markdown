## 题面

设 E 是一个有限集，令 $\mathfrak{L}$ 和 $\mathfrak{G}$ 为 $\mathfrak{P}(\mathbf{E})$ 的两个不相交的非空子集，并且让 $\lambda, h, k, l$ 是四个整数 $\geqslant 1$ 且满足以下性质：(i) 对每个 $\mathbf{A} \in \mathfrak{L}$ 和每个 $\mathbf{B} \in \mathfrak{G}$ , Card $(\mathbf{A} \cap \mathbf{B}) \geqslant \lambda$ ； (ii) 对于每个 $\mathbf{A} \in \mathfrak{L}$ , Card $(\mathbf{A}) \geqslant h$ ； （iii） 对于每个 $\mathbf{B} \in \mathfrak{G}$ , Card $(\mathbf{B}) \leqslant k$ ； (iv) 对每个 $x \in \mathbf{E}$ ， $\mathfrak{L} \cup \mathfrak{G}$ 中包含 $x$ 的元素的个数恰好是 $l$ . 证明 Card $(\mathbf{E}) \leqslant hk / \lambda$ 。（令 $(a_i)_{1 \leqslant i \leqslant n}$ 为E的不同元素按某种顺序排列成的序列，并且对每个 $i$ 令 $r_i$ 为 $\mathfrak{L}$ 中 $a_i$ 所属的元素的个数。证明，如果 Card $(\mathfrak{L}) = s$ 和 Card $(\mathfrak{G}) = t$ ，那么我们有

$$
\sum_ {i = 1} ^ {n} r _ {i} \leqslant s h, \quad \sum_ {i = 1} ^ {n} (l - r _ {i}) \leqslant t k, \quad \text { 且 } \quad \sum_ {i = 1} ^ {n} r _ {i} (l - r _ {i}) \geqslant \lambda s t.)
$$

为使 Card (E) 等于 $hk / \lambda$ ，必要且充分的条件是：对于每个 $A \in \mathfrak{L}$ 和每个 $B \in \mathfrak{C}$ ，我们有 Card (A) = $h$ , Card (B) = $k$ ,

Card $(\mathbf{A} \cap \mathbf{B}) = \lambda$ ，并且存在一个 $r \leqslant l$ ，使得对于每一个 $x \in \mathbf{E}$ ， $\mathfrak{L}$ 中 $x$ 所属的元素个数等于 $r$ .

## 解答

英文印本及题面中的 (ii) 写成了 $|A|\ge h$，但所求结论需 $|A|\le h$。按印本取 $|E|=4$、$\mathfrak L$ 为全部三元集、$\mathfrak G$ 为全部二元集、$\lambda=h=1,k=2,l=6$。每个三元集与二元集相交，而每点在两类中各出现三次，所有原假设成立。结论却要求 $4\le2$。

以下证 $|A|\le h$ 的正确版本。记 $n=|E|$、$s=|\mathfrak L|,t=|\mathfrak G|$、$r_x$ 为 $x$ 的 $\mathfrak L$ 次数，令 $R=\sum_x r_x,T=\sum_x(l-r_x)$。按成员计数得到 $R\le sh,T\le tk$；按交集计数得到 $\sum_x r_x(l-r_x)=\sum_{A,B}|A\cap B|\ge\lambda st$。另一方面，Cauchy–Schwarz 给出
\[
\sum_x r_x(l-r_x)
=lR-\sum_xr_x^2\le lR-\frac{R^2}{n}=\frac{RT}{n}
\le\frac{sthk}{n}.
\]
所以 $n\le hk/\lambda$。因 $s,t,\lambda$ 皆正，等号要求各步均取等。这等价于每个 $|A|=h$、$|B|=k$、每对交大小 $\lambda$，且 Cauchy–Schwarz 的等号条件要求所有 $r_x$ 相等。反过来这些条件使每步等式成立，故也充分。

---
