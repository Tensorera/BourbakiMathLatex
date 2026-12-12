## 题面

设 $\mathbf{G}$ 为作用于集合 $\mathbf{X}$ 上的群。称 $\mathbf{P}$（分别为 $\mathbf{C}$）为 $\mathbf{X}$ 的子集，并将其称为 G-填充集（分别为 G-覆盖集），如果对每个 $s \neq e$（$\mathbf{G}$ 中的），都有 $s\mathbf{P} \cap \mathbf{P} = \emptyset$（分别地，如果 $\mathbf{X} = \bigcup_{s \in \mathbf{G}} s\mathbf{C}$）。称同时为 G-填充集和 G-覆盖集的子集 $\mathbf{P}$ 为 G-铺砌集。

**a)** 假设 X 局部紧，G 可数，连续地作用于 X，并且 X 上存在一个在 G 下不变的非零正测度 $\mu$。令 P、C 为 $\mu$-可积的 G-填充集和 G-覆盖集。证明 $\mu(C) \geqslant \mu(P)$。（注意，$\mu(C) \geqslant \sum_{s \in G} \mu(C \cap sP)$。）

**b)** 假设此外 X 上存在一个与 X 的拓扑相容的一致结构，并且有一个由 G 不变的开围道组成的基本系 S。另一方面，令 $\Delta(G)$ 为 X 的所有可积 G-覆盖集 C 的 $\mu(C)$ 的下确界。令 V 为属于 S 的一个围道，令 $a \in X$ 满足 $\mu(V(a)) > \Delta(G)$；证明存在 $s \in G$，使得 $s \neq e$ 且 $(a, sa) \in \overline{V} \circ V$。

**c)** 假设 X 是局部紧群，$\mu$ 是左 Haar 测度，G 是 X 的一个可数子群，并通过左平移作用。沿用对 $\Delta(G)$ 的定义（见 $b$），证明，若 A 是 X 的可积子集且 $\mu(A) > \Delta(G)$，则存在 $s \in G \cap AA^{-1}$，使 $s \neq e$。特殊情形：若 $X = R^n$，且 G 是秩为 $n$ 的离散子群，则 $\mathbf{R}^n: \Delta(G)$ 等于 G 关于 Z 的一个基相对于 $\mathbf{R}^n$ 的典范基的行列式绝对值；若 A 是内部非空的对称闭凸集 $^5$（在 $\mathbf{R}^n$ 中），且 $\mu(A) \geqslant 2^n \Delta(G)$，证明 $A \cap G$ 中存在一个异于 0 的点（Minkowski 定理）。

**d)** 在 a) 的假设下，令 $f$ 为一个 $\geqslant 0$ 且 $\mu$-可积的定义在 $X$ 上的函数。证明存在 $a, b$ 属于 $X$ 的两个点，使得 $\mu(C) \sum_{s \in G} f(sa) \geqslant \int_X f(x) d\mu(x)$ 且 $\mu (\mathrm{P})\sum_{s\in \mathbb{G}}f(sb)\leqslant \int_{\mathbb{X}}f(x)d\mu (x).$（注意，若 $g$ 是一个可积函数 $\geqslant 0$，E 是

$\mu$-可积集 $\mathbf{X}$ 中，则存在 $c \in \mathbf{E}$，使得 $\int_{\mathbf{E}} g(x) d\mu(x) \leqslant g(c)\mu(\mathbf{E})$，并存在 $c' \in \mathbf{E}$，使得 $\int_{\mathbf{E}} g(x) d\mu(x) \geqslant g(c')\mu(\mathbf{E})$。

## 解答

**(a)** $sP$ 两两不交，而 $sC$ 的并覆盖 $X$。由可数可加性、平移不变，
\[
\mu(C)\ge\sum_{s\in G}\mu(C\cap sP)
=\sum_{s\in G}\mu(s^{-1}C\cap P)\ge\mu(P),
\]
最后一步因这些后项覆盖 $P$，无需不交。

**(b)** 若 $\mu(V(a))>\Delta(G)$，选紧集 $K\subset V(a)$ 仍满足 $\mu(K)>\Delta(G)$，再选可积覆盖集 $C$ 使 $\mu(C)<\mu(K)$。开集内正则性保证紧集可选，即使开集测度无穷。由 (a)，$K$ 不能是填充集，故有 $s\ne e$ 使 $K\cap sK\ne\varnothing$。取 $y$ 在此交中，$G$-不变性给 $(a,y)\in V$ 与 $(sa,y)\in V$，从而 $(a,sa)\in V^{-1}\circ V$。原英文印本的围道记号是逆关系 $V^{-1}$，不是拓扑闭包。

**(c)** 若 $\mu(A)>\Delta(G)$，(a) 同样说明 $A$ 不是填充集，取 $x\in A\cap sA$，则 $x=sy$、$y\in A$，故 $s=xy^{-1}\in AA^{-1}\setminus\{e\}$。对满秩格，整格基的半开基本平行多面体是可积铺砌集，测度为基行列式的绝对值。它本身是覆盖集，而 (a) 保证没有测度更小的覆盖集，故等于 $\Delta(G)$。

若对称闭凸集 $A$ 满足 $\mu(A)>2^n\Delta(G)$，从 $\tfrac12 A$ 取可积紧子集 $K$ 使 $\mu(K)>\Delta(G)$。上述结论给非零格点属于 $K-K\subset A$，其中包含关系来自对称和凸性。若体积恰等于阈值，$A$ 有限体积，故有界：若无界，对称性和闭凸性使 $A$ 含一整条过零直线（从无界点归一化取极限方向，再缩放），与内部的一个小球作凸组合，会包含沿该直线的一条正宽无界管，体积无穷。因此 $A$ 紧。对 $(1+1/j)A$ 用严格情形，各得一个非零格点。它们都在紧集 $2A$，其中格点有限，故有一个非零格点反复出现。闭性使其属于 $A$，得到 Minkowski 定理。

**(d)** 令 $F(x)=\sum_{s\in G} f(sx)$。Tonelli 和不变性给
\[
\int_C F\,d\mu=\sum_s\int_{sC}f\,d\mu\ge\int_Xf\,d\mu,
\qquad
\int_P F\,d\mu=\sum_s\int_{sP}f\,d\mu\le\int_Xf\,d\mu.
\]
因为 $C$ 的可数平移覆盖且 $\mu\ne0$，$\mu(C)>0$。若每个 $a\in C$ 都使 $\mu(C)F(a)<\int_X f$，则在 $C$ 上积分这个严格点态不等式产生矛盾。因此有题给的 $a$。若 $\mu(P)>0$，同理用反向不等式得 $b\in P$。若 $\mu(P)=0$，右侧要求自动成立（依非负积分约定 $0\cdot+\infty=0$），可任取 $b\in X$。

---
