## 题面

¶ 设 E 是一个含有 2m 个元素的集合，设 q 是一个整数 < m，并令 F 为 P(E) 的所有满足以下性质的子集 S 的集合：若 X 和 Y 是 S 中两个不同的元素且 X ⊂ Y，则 Y --- X 至多有 2q 个元素。

(a) 让 $\mathfrak{M} = (\mathrm{A}_i)_{1\leqslant i\leqslant p}$ 为 $\mathcal{F}$ 中的元素，使得 $p = \operatorname{Card}(\mathfrak{M})$ 尽可能大。证明 $m - q\leqslant \operatorname{Card}(\mathrm{A}_i)\leqslant m + q$ 对于 $1\leqslant i\leqslant p$ 。（用反证法论证。例如，假设存在指标 $i$ 使得 $\operatorname{Card}(\mathrm{A}_i) < m - q$ ，并考虑那些 $\mathrm{A}_i$ （对于它们 $\operatorname{Card}(\mathrm{A}_i)$ 具有最小可能值 $m - q - s$ （其中 $s\geqslant 1$ ））。设 $\mathrm{A}_1,\ldots ,\mathrm{A}_r$ 为这些集合，令 $\mathfrak{G}$ 为E的子集的集合，其中每个子集都是某些 $\mathrm{A}_i(1\leqslant i\leqslant r)$ 与一个 $2q + 1$ 个元素的、包含于 $\mathrm{E} - \mathrm{A}_i$ 的子集的并 . 证明 $\mathfrak{G}$ 至少包含 $r + 1$ 个元素（参见练习12），并且如果 $\mathrm{B}_1,\ldots ,\mathrm{B}_{r + 1}$ 是 $r + 1$ 个不同元素（属于 $\mathfrak{G}$ ），则其元素为 $\mathrm{B}_j(1\leqslant j\leqslant r + 1)$ 以及 $\mathrm{A}_i(r + 1\leqslant i\leqslant p)$ 的集合属于 $\mathcal{F}$ ，与假设相反。）

(b) 由（a）推出元素个数 $p$ （每个 $\mathfrak{S} \in \mathcal{F}$ 的元素个数）满足不等式

$$
p \leqslant \sum_ {k = 0} ^ {2 q} \binom {2 m} {m - q + k}.
$$

(c) 当2m或2q被替换为奇数时，建立与（a）和（b）类似的结果。

## 解答

---
