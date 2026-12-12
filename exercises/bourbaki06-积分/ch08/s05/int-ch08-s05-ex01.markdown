## 题面

设 X 为局部紧空间，$\mathfrak{F}$ （或 $\mathfrak{F}(X)$ ）为 X 的闭子集的集合。对 X 的每个紧子集 K、K 的每个紧邻域 L 以及 L 的唯一一致结构的每个邻偶 V，令 $Q(K,L,V)$ 为 $\mathfrak{F}$ 中满足下列两个条件的元素对 (A,B) 的集合

$$
\mathrm{A} \cap \mathrm{K} \subset \mathrm{V} (\mathrm{B} \cap \mathrm{L}) \quad \text { and } \quad \mathrm{B} \cap \mathrm{K} \subset \mathrm{V} (\mathrm{A} \cap \mathrm{L}).
$$

**a)** 证明诸集合 $\mathbf{Q}(\mathbf{K},\mathbf{L},\mathbf{V})$ 构成 $\mathfrak{F}$ 上一个分离一致结构的邻偶基本系。

**b)** 设 $\mathcal{U}$ 是一个与 X 的拓扑相容的一致结构。对 X 的每个紧子集 K 与 $\mathcal{U}$ 的每个邻偶 W，令 P(K, W) 为 $\mathfrak{F}$ 中满足下列两个条件的元素对 (A, B) 的集合

$$
\mathrm{A} \cap \mathrm{K} \subset \mathrm{W} (\mathrm{B}) \quad \text { and } \quad \mathrm{B} \cap \mathrm{K} \subset \mathrm{W} (\mathrm{A}).
$$

证明诸集合 $\mathbf{P}(\mathbf{K},\mathbf{W})$ 构成 $a$ ) 中定义的一致结构的邻偶基本系。

**c)** 设 $X'$ 是 X 的 Alexandroff 紧化，$\omega$ 是 $X'$ 的无穷远点；对 X 的每个闭子集 A，令 $A' = A \cup \{\omega\}$ 。证明映射 $A \mapsto A'$ 是 a) 中定义的一致空间 $\mathfrak{F}(X)$ 到 $\mathfrak{F}(X')$ 的由含 $\omega$ 的闭子集构成的子空间上的一个同构（利用 b)）。由此推出 $\mathfrak{F}(X)$ 是紧的（cf. GT, II, §4, Exer. 15）。

## 解答

**a), b)** 局部紧 Hausdorff 空间有相容一致结构，例如可取单点紧化的一致结构的限制。先对任一此类 $\mathcal U$ 证明 $P(K,W)$ 构成分离一致结构的基本系。可将 $W$ 取为对称邻偶。对两个基本邻偶，取紧集的并及 $W$ 的交，得到共同细化。给 $P(K,W)$，取紧邻域 $L$ 包含 $K$，并取对称邻偶 $V$ 使 $V(K)\subset L$、$V\circ V\subset W$（第一个条件可由 $K$ 的紧性选取）。则
$$
P(L,V)\circ P(L,V)\subset P(K,W).
$$
确实，对 $a\in A\cap K$，先取 $b\in B$ 与 $a$ 为 $V$ 邻偶，由此 $b\in L$，再取 $c\in C$ 与 $b$ 为 $V$ 邻偶，便得 $a\in W(C)$；反方向一样。分离性来自闭性：若 $a\in A\setminus B$，取 $K=\{a\}$ 和足够小的邻偶 $W$ 使 $W(a)\cap B=\varnothing$。

再比较两族。给定 $Q(K,L,V)$，$\mathcal U$ 在紧集 $L$ 上诱导其唯一相容一致结构，故可取对称 $W\in\mathcal U$，使 $W|_{L\times L}\subset V$；又可使 $W(K)\subset L$。于是 $P(K,W)\subset Q(K,L,V)$。反过来给定 $P(K,W)$，取任一紧邻域 $L$ 及 $V=W|_{L\times L}$，则 $Q(K,L,V)\subset P(K,W)$。故两族等价，且给出相同的分离一致结构。

**c)** 采用来自 $X'$ 的相容一致结构。在紧空间 $X'$ 中，可在 **b)** 中取 $K=X'$，所以闭集的一致结构就是双向全体包含的 Hausdorff 邻偶。给 $X'$ 中一个对称开邻偶 $V$，取较小对称开邻偶 $W\subset V$，令 $K=X'\setminus W(\omega)$，它是 $X$ 中的紧集。若 $(A,B)\in P(K,W|_{X\times X})$，则 $A'\subset V(B')$：落在 $K$ 的点由 $P$ 的条件接近 $B$，其余点则接近 $\omega\in B'$。对称条件同理。反过来给 $P(K,W|_{X\times X})$，取 $X'$ 的较小对称邻偶 $V\subset W$ 使 $V(K)$ 不含 $\omega$。若 $A',B'$ 互相落入对方的 $V$ 邻域，则从 $A\cap K$ 或 $B\cap K$ 找到的对应点不能是 $\omega$，故得到所需的 $P$ 条件。可见 $A\mapsto A'$ 为一致同构，且其像恰为所有含 $\omega$ 的闭集。这个条件在紧 Hausdorff 超空间中闭（不含 $\omega$ 的闭集与它有分离邻偶），而紧空间的闭集超空间是紧的（GT II §4 习题 15）。故 $\mathfrak F(X)$ 紧。

---
