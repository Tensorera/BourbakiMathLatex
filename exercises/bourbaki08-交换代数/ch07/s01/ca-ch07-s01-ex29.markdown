## 题面

**第 29 题**

设 A 为整闭整环，K 为其分式域。

**(a)** 设 L 为 K 的代数扩张，B 为 A 在 L 中的整闭包。证明对 A 的每个分式理想 a，若记 b = aB，则 $\tilde{b} \cap A = \tilde{a}$。（将问题化为 $A \subset \tilde{a}$ 的情形，换言之为 A: $a \subset A$，并证明 B: $b \subset B$；为此，取 $x \in B$ : b，令 $c_i$（ $1 \leqslant i \leqslant n$）为 x 在 K 上的极小多项式的系数；注意对所有 $y \in a$，元素 $c_i y^i$（ $1 \leqslant i \leqslant n$）属于 A，并推出 $c_i$ 属于 A。）

**(b)** 令 C 为任意一族不定元上的多项式环 $\mathbf{A}[\mathbf{X}_{\lambda}]_{\lambda \in L}$。证明对 A 的每个分式理想 $\mathfrak{a}$，若记 $\mathfrak{c} = \mathfrak{aC}$，则 $\tilde{\mathfrak{c}} \cap \mathbf{A} = \tilde{\mathfrak{a}}$（同法）。

## 解答

分式理想的一般式应写为 $\widetilde{\mathfrak b}\cap K=\widetilde{\mathfrak a}$、$\widetilde{\mathfrak c}\cap K=\widetilde{\mathfrak a}$。若与 $A$ 取交，则两式右边也须再与 $A$ 取交；当 $\mathfrak a$ 为整理想时就是题列原式。比如 $A=\mathbb Z$、$\mathfrak a=\tfrac12\mathbb Z$ 表明分式情形不能保留原式。

**(a)** 若 $x\in K$ 不属于 $\widetilde{\mathfrak a}$，则有 $u\in A:\mathfrak a$ 使 $ux\notin A$。此时 $u\mathfrak b\subseteq B$，但 $ux\notin B$（因 $B\cap K=A$），所以 $x\notin\widetilde{\mathfrak b}$。

反之，设 $x\in\widetilde{\mathfrak a}$，取任意 $t\in B:\mathfrak b$，只须证 $tx\in B$。零元情形显然；设 $t,x\ne0$，记 $c_i$ 为 $t$ 的首一极小多项式中第 $i$ 个非首项系数。对 $0\ne y\in\mathfrak a$，$ty\in B$，所以它的极小多项式的对应系数 $c_i y^i$ 均在 $A$（因为 $A$ 整闭）。这意味着 $c_i\mathfrak a^i\subset A$：在每个包含 $A$ 的赋值环中，对 $y_1,\ldots,y_i\in\mathfrak a$ 选赋值最小的一项 $y_j$，有
$$
v(c_i y_1\cdots y_i)\ge v(c_i y_j^i)\ge0 .
$$
再对这些赋值环取交即可。由除子的乘法与除性包相容，$x^i\in\widetilde{\mathfrak a^i}$，故 $c_i x^i\in A$。这些正是 $tx$ 的首一极小多项式的系数，故 $tx$ 整于 $A$，即在 $B$ 内。

**(b)** 第一个方向与 (a) 相同，因为 $C\cap K=A$。反之若 $x\in\widetilde{\mathfrak a}$，取 $t\in C:\mathfrak a C$。取 $0\ne y\in\mathfrak a$，则 $ty\in C$，故 $t$ 是 $K$ 系数多项式。其每个系数 $u$ 满足 $u\mathfrak a\subset A$（因 $ty'\in C$ 对每个 $y'\in\mathfrak a$ 成立）。于是 $xu\in A$，故 $xt\in C$。由双传递子判据 $x\in\widetilde{\mathfrak a C}$，得到所称等式。

---
