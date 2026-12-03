## 题面

设 $\mathbf{G}$ 为作用于集合 $\mathbf{X}$ 上的群。称 $\mathbf{P}$（分别为 $\mathbf{C}$）为 $\mathbf{X}$ 的子集，并将其称为 G-填充集（分别为 G-覆盖集），如果对每个 $s \neq e$（$\mathbf{G}$ 中的），都有 $s\mathbf{P} \cap \mathbf{P} = \emptyset$（分别地，如果 $\mathbf{X} = \bigcup_{s \in \mathbf{G}} s\mathbf{C}$）。称同时为 G-填充集和 G-覆盖集的子集 $\mathbf{P}$ 为 G-铺砌集。

**a)** 假设 X 局部紧，G 可数，连续地作用于 X，并且 X 上存在一个在 G 下不变的非零正测度 $\mu$。令 P、C 为 $\mu$-可积的 G-填充集和 G-覆盖集。证明 $\mu(C) \geqslant \mu(P)$。（注意，$\mu(C) \geqslant \sum_{s \in G} \mu(C \cap sP)$。）

**b)** 假设此外 X 上存在一个与 X 的拓扑相容的一致结构，并且有一个由 G 不变的开围道组成的基本系 S。另一方面，令 $\Delta(G)$ 为 X 的所有可积 G-覆盖集 C 的 $\mu(C)$ 的下确界。令 V 为属于 S 的一个围道，令 $a \in X$ 满足 $\mu(V(a)) > \Delta(G)$；证明存在 $s \in G$，使得 $s \neq e$ 且 $(a, sa) \in \overline{V} \circ V$。

**c)** 假设 X 是局部紧群，$\mu$ 是左 Haar 测度，G 是 X 的一个可数子群，并通过左平移作用。沿用对 $\Delta(G)$ 的定义（见 $b$），证明，若 A 是 X 的可积子集且 $\mu(A) > \Delta(G)$，则存在 $s \in G \cap AA^{-1}$，使 $s \neq e$。特殊情形：若 $X = R^n$，且 G 是秩为 $n$ 的离散子群，则 $\mathbf{R}^n: \Delta(G)$ 等于 G 关于 Z 的一个基相对于 $\mathbf{R}^n$ 的典范基的行列式绝对值；若 A 是内部非空的对称闭凸集 $^5$（在 $\mathbf{R}^n$ 中），且 $\mu(A) \geqslant 2^n \Delta(G)$，证明 $A \cap G$ 中存在一个异于 0 的点（Minkowski 定理）。

**d)** 在 a) 的假设下，令 $f$ 为一个 $\geqslant 0$ 且 $\mu$-可积的定义在 $X$ 上的函数。证明存在 $a, b$ 属于 $X$ 的两个点，使得 $\mu(C) \sum_{s \in G} f(sa) \geqslant \int_X f(x) d\mu(x)$ 且 $\mu (\mathrm{P})\sum_{s\in \mathbb{G}}f(sb)\leqslant \int_{\mathbb{X}}f(x)d\mu (x).$（注意，若 $g$ 是一个可积函数 $\geqslant 0$，E 是

$\mu$-可积集 $\mathbf{X}$ 中，则存在 $c \in \mathbf{E}$，使得 $\int_{\mathbf{E}} g(x) d\mu(x) \leqslant g(c)\mu(\mathbf{E})$，并存在 $c' \in \mathbf{E}$，使得 $\int_{\mathbf{E}} g(x) d\mu(x) \geqslant g(c')\mu(\mathbf{E})$。

## 解答

---
