## 题面

设 G 为某个群的族 $(G_{i})_{i\in I}$ 的自由积。设 S 为 G 的与诸 $G_{i}$ 之一共轭的子群组成的集合，并设 $\Theta$ 为 S 中所有元素的并。

(a) 设 $\mathbf{H}, \mathbf{H}' \in \mathbf{S}$ ，其中 $\mathbf{H} \neq \mathbf{H}'$ ，并设 $x \in \mathbf{H} - \{e\}$ , $x' \in \mathbf{H}' - \{e\}$ 。证明 $xx' \in \mathbf{G} - \Theta$ 。（化归到 $\mathbf{H}$ 是诸 $\mathbf{G}_i$ 之一的情形；将 $\mathbf{H}'$ 写成形式 $y\mathrm{G}_j y^{-1}$ ，并像前一习题那样进行。）

(b) 设 $\mathbf{C}$ 为 $\mathbf{G}$ 的一个含于 $\Theta$ 的子群。证明存在 $\mathbf{H} \in \mathbf{S}$ ，使得 $\mathbf{C} \subset \mathbf{H}$ 。

(c) 设 C 为 G 的一个其所有元素均为有限阶的子群。证明 C 含于 $\Theta$ （参见习题 27）；由此推出 C 含于诸 $G_{i}$ 之一的一个共轭之中。

## 解答

**(a)** 共轭化归到 $H=G_i$、$H'=yG_jy^{-1}$。按自由积的交错正常形，去掉 $y$ 可能的首端 $G_i$ 块与尾端 $G_j$ 块，写成 $y=a z b$，其中 $a\in G_i,b\in G_j$，$z$ 为空或其首块不在 $G_i$、尾块不在 $G_j$。用 $a^{-1}$ 再共轭后，所考察的积写成 $u z v z^{-1}$，其中 $1\ne u\in G_i$、$1\ne v\in G_j$。

若 $z$ 非空，刚列出的端块条件保证这个字已既约，且首尾属于不同的因子群。若 $z$ 为空，则 $H\ne H'$ 保证 $i\ne j$，所以 $uv$ 也有此性质。无论何种情形，字的长度 $m\ge2$，而其正 $k$ 次幂的长度是 $km$。若该字共轭于某因子群内的 $w$，写作 $q w q^{-1}$，则其正 $k$ 次幂长度恒至多 $2|q|+1$，因为 $w^k$ 留在同一因子群。矛盾。因此原积不属于 $\Theta$。

**(b)** 若 $C$ 非平凡，选 $x\in C\setminus\{e\}$ 及含它的某个 $H\in S$。任一 $x'\in C\setminus\{e\}$ 属于某个 $H'\in S$。若 $H'\ne H$，由 (a) 得 $xx'\notin\Theta$，而 $xx'\in C$，矛盾。因此 $C\subseteq H$。$C$ 平凡且 $S$ 非空时结论直接成立；若因子族为空，则 $\Theta$ 为空，$C\subseteq\Theta$ 的前提不能发生。

**(c)** 习题 27(b) 用于公共子群平凡的情形，说明每个有限阶元素都共轭到一个因子群，故 $C$ 落在 $\Theta$，再用 (b)。这里“诸因子之一”隐含因子族非空。若允许空族，则 $G=C=\{e\}$，但不存在所称的因子。

---
