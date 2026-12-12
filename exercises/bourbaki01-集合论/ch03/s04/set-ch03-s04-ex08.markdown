## 题面

(a) 设 E 是一个分配格（§ 1，习题 16）。如果 $a$ 在E中不可约（习题7），证明该关系 $a \leqslant \sup (x, y)$ 蕴含 $a \leqslant x$ 或 $a \leqslant y$ .

(b) 设 E 是一个有限分配格，并设 J 为其不可约元素的集合，按诱导序排列。证明该同构 $x \to \mathrm{S}(x)$ （将 E 映到 $\mathfrak{P}(\mathbf{J})$ 的一个子集上，定义于练习7（b）中）满足 $\mathrm{S}(\sup(x,y)) = \mathrm{S}(x) \cup \mathrm{S}(y)$ 。由此推出，若 $J^{*}$ 是将 J 赋予相反序关系后得到的有序集，则 E 同构于递增映射所组成的集合 $\mathcal{A}(\mathbf{J}^{*}, \mathbf{I})$ （由 $J^{*}$ 到 $I = \{0, 1\}$ 中的递增映射）（§1，习题6）。

(c) 在（b）的假设下，设 P 为 J 中除 E 的最小元素以外的元素组成的集合。对每个 $x \in E$ ，让 $y_{1}, \ldots, y_{k}$ 为区间 $]x, \rightarrow[$ 在 E 中的互不相同的极小元素；对每个指标 i，设 $q_{i}$ 为 P 中的一个元素，使得 $q_{i} \notin S(x)$ 和 $q_{i} \in S(y_{i})$ 。证明元素 $q_{1}, \ldots, q_{k}$ 中任意两个都不可比较。

(d) 反之，设 $q_1, \ldots, q_k$ 是 $k$ 个元素（属于 $\mathbf{P}$ ），其中任意两个都不可比较。设 $u = \sup (q_1, \ldots, q_k)$ 并令

$$
v _ {i} = \sup _ {1 \leqslant j \leqslant k, j \neq i} (q _ {j}) \quad (1 \leqslant i \leqslant k).
$$

证明 $v_{i} < u$ 对于 $1 \leqslant i \leqslant k$ . 设 $x = \inf (v_{1}, \ldots, v_{k})$ 并令

$$
y _ {i} = \inf _ {1 \leqslant j \leqslant k, J \neq i} (v _ {j}).
$$

证明 $x < y_i$ 对于每个指标 $i$ ，并推断出区间 $]x, \to[$ 至少有 $k$ 个不同的极小元素。

## 解答

**(a)** 若 $a\le x\vee y$，则分配律给出 $a=(a\wedge x)\vee(a\wedge y)$。不可约性使其中一个等于 $a$，即 $a\le x$ 或 $a\le y$。

**(b)** 应用 (a) 得 $S(x\vee y)=S(x)\cup S(y)$。每个非空下集 $D$ 在有限偏序 $J$ 中都等于 $S(\bigvee D)$：若 $q\le\bigvee D$，由 (a) 反复应用得 $q\le d$ 对某个 $d\in D$ 成立，故 $q\in D$。因此 $E$ 与 $J$ 的非空下集偏序同构；下集的特征函数恰是 $J^*$ 到 $I$ 的递增映射。依第 7 题的定义，$E$ 的最小元 $\bot$ 本身也不可约，且属于所有 $S(x)$，所以原文“所有递增映射”须补上在 $\bot$ 取值 $1$ 的条件（全零映射并不在像中）。若改用 $J\setminus\{\bot\}$，下集允许为空，便得到其反序到 $I$ 的全部递增映射。

**(c)** 对每个 $i$，$x<x\vee q_i\le y_i$，由 $y_i$ 的极小性得 $x\vee q_i=y_i$。若 $q_i\le q_j$，则 $y_i\le y_j$，和它们是相异的极小上方点矛盾。

**(d)** 用 (a) 反复应用及 $q_i$ 的互不可比，得 $q_i\not\le v_i$，故 $v_i<u$；对 $j\ne i$ 又有 $q_i\le v_j$，所以 $q_i\le y_i$ 但 $q_i\not\le x$，即 $x<y_i$。若 $i\ne j$，则 $y_i\wedge y_j=x$（两边合在一起取遍所有 $v_l$）。在每个非空 $(x,y_i]$ 中取极小元；它也是全体严格大于 $x$ 的元中的极小元，并且不会与另一项所取的相同，否则会落到 $y_i\wedge y_j=x$ 以下。故至少有 $k$ 个。$k=1$ 时按空并、空交等于最小元、最大元同样成立。

---
