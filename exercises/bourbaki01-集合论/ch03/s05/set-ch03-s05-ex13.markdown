## 题面

¶ 设 E 是一个含有 2m 个元素的集合，设 q 是一个整数 < m，并令 F 为 P(E) 的所有满足以下性质的子集 S 的集合：若 X 和 Y 是 S 中两个不同的元素且 X ⊂ Y，则 Y --- X 至多有 2q 个元素。

(a) 让 $\mathfrak{M} = (\mathrm{A}_i)_{1\leqslant i\leqslant p}$ 为 $\mathcal{F}$ 中的元素，使得 $p = \operatorname{Card}(\mathfrak{M})$ 尽可能大。证明 $m - q\leqslant \operatorname{Card}(\mathrm{A}_i)\leqslant m + q$ 对于 $1\leqslant i\leqslant p$ 。（用反证法论证。例如，假设存在指标 $i$ 使得 $\operatorname{Card}(\mathrm{A}_i) < m - q$ ，并考虑那些 $\mathrm{A}_i$ （对于它们 $\operatorname{Card}(\mathrm{A}_i)$ 具有最小可能值 $m - q - s$ （其中 $s\geqslant 1$ ））。设 $\mathrm{A}_1,\ldots ,\mathrm{A}_r$ 为这些集合，令 $\mathfrak{G}$ 为E的子集的集合，其中每个子集都是某些 $\mathrm{A}_i(1\leqslant i\leqslant r)$ 与一个 $2q + 1$ 个元素的、包含于 $\mathrm{E} - \mathrm{A}_i$ 的子集的并 . 证明 $\mathfrak{G}$ 至少包含 $r + 1$ 个元素（参见练习12），并且如果 $\mathrm{B}_1,\ldots ,\mathrm{B}_{r + 1}$ 是 $r + 1$ 个不同元素（属于 $\mathfrak{G}$ ），则其元素为 $\mathrm{B}_j(1\leqslant j\leqslant r + 1)$ 以及 $\mathrm{A}_i(r + 1\leqslant i\leqslant p)$ 的集合属于 $\mathcal{F}$ ，与假设相反。）

(b) 由（a）推出元素个数 $p$ （每个 $\mathfrak{S} \in \mathcal{F}$ 的元素个数）满足不等式

$$
p \leqslant \sum_ {k = 0} ^ {2 q} \binom {2 m} {m - q + k}.
$$

(c) 当2m或2q被替换为奇数时，建立与（a）和（b）类似的结果。

## 解答

**(a)** 设极大家族出现小于 $m-q$ 的大小，记最小值为 $a=m-q-s$，并设 $A_1,\ldots,A_r$ 是全部此大小的成员。它们的所有 $(a+2q+1)$ 元超集组成的集合至少有 $r+1$ 个，因为 $2a+2q+1<2m$，可用第 12 题 (b) 的度数计数（$a=0$ 时同一计数照用）。以其中 $r+1$ 个不同超集 $B_j$ 替换 $A_1,\ldots,A_r$。任何旧成员若包含某个 $B_j$（包括相等），就包含产生该 $B_j$ 的 $A_i$，差至少 $2q+1$，原家族已不允许。若旧成员包含于 $B_j$，旧成员大小至少 $a+1$，故差至多 $2q$。新成员彼此同大小，不能严格包含。这就得到一个更大家族，矛盾。对全家族取补集保持条件，同样排除大于 $m+q$ 的大小。

**(b)** 所以任一最大族只用中央的 $2q+1$ 个大小层，求和即得上界。而取这些层的全体显然符合条件，因此上界可达。

**(c)** 一般设全集大小 $N$，允许的最大差为 $d<N$。同 (a) 替换最小层，每次添 $d+1$ 个点，可排除任何低于 $a=\lfloor(N-d)/2\rfloor$ 的大小，因此最大族只用 $a$ 至 $N-a$。若 $N-d$ 为偶数，此区间正含 $d+1$ 层，取其全体为唯一最大族。若 $N-d$ 为奇数，两端大小为 $a,b=N-a=a+d+1$。两端之间的包含均不允许。在这两层的正则二分包含图中，任取下端的 $r$ 点，至少有 $r$ 个上端邻点（同第 12 题 (a)）。故两端层在家族中的总数不超过一个端层大小 $\binom Na$，其余各层直接按全体计数。于是上界为
\[
\sum_{j=0}^d \binom N{a+j},
\]
可由大小 $a,\ldots,a+d$ 的所有层达到，或者取右移一层的窗口。若求最大族本身，这两种是全部：两端二分图连通，因为两个仅相差一元素的 $a$ 元集有公共的 $b$ 元超集，任意下端点可经这样的变化连接；$a=0$ 时直接成立。在连通正则图中，非空真下端集合的邻点严格多于其点数（若相等，则其邻点的所有边都已连回那个集合，造成割裂）。故等号时只能完整取一个端层、舍掉另一个，且填满中间各层。

---
