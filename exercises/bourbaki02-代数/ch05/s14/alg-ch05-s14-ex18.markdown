## 题面

设 K 是一个域，$\mathbf{K}((\mathbf{X}))$ 是 K 上一个未定元的形式幂级数域（IV，第 38 页）。证明 $\operatorname{tr}.\deg_{\mathbf{K}}\mathbf{K}((\mathbf{X}))=\operatorname{Card}(\mathbf{K}^{\mathbf{N}})$ 。区分两种情形：

a) 若 $\operatorname{Card}(\mathbf{K}) < \operatorname{Card}(\mathbf{K}^{\mathbf{N}})$ ，注意 $\operatorname{Card}(\mathbf{K}((\mathbf{X}))) = \operatorname{Card}(\mathbf{K}^{\mathbf{N}})$ 。

b) 若 $\operatorname{Card}(K) = \operatorname{Card}(K^{N})$ ，设 P 是 K 的素子域，S 是 $\operatorname{K}((X))$ 中一个在 K 上代数无关的无限元素集，T 是属于 S 的所有形式幂级数的系数所成的集合。设 L 是域 K(S) 在

K((X)) 中的相对代数闭包，并设 u 是 L 的一个元素；存在一个方程 $g(s_{1}, \ldots, s_{m}, u) = 0$ ，其中 $g \neq 0$ 是 $K[X_{1}, \ldots, X_{m}, X_{m+1}]$ 中的一个多项式，而 $s_{1}, \ldots, s_{m}$ 是 S 的元素。设 A 是多项式 g 的系数所成的集合，$C(u)$ 是形式幂级数 u 的系数所成的集合；证明域 $P(T)(A \cup C(u))$ 在 $P(T \cup A)$ 上是代数的（用 $\Omega$ 表示 K 的一个代数闭包，证明否则将存在无穷多个形式幂级数 $v \in \Omega((X))$ 满足方程 g（ $s_{1}, \ldots, s_{m}, v) = 0$ ）。利用习题 1，证明若 $\text{Card}(S) < \text{Card}(K)$ ，则 K 在 $P(T)$ 上的超越次数是无限的，并由此推出在这种情形 L 异于 $K((X))$ （若 $(t_{n})_{n \geqslant 0}$ 是 K 中在 $P(T)$ 上代数无关的一个无穷序列，考虑形式幂级数 $\sum_{n=0}^{\infty} t_{n} X^{n}$ ）。

## 解答

首先 $|K((X))|=|K^{\mathbf N}|$。一边由幂级数给出，另一边因为 Laurent 级数是可数多个 $X^{-j}K[[X]]$ 的并。

**a)** 若 $|K|<|K^{\mathbf N}|$，后一基数不可数。习题 1 的基数公式应用于 $K((X))/K$，迫使其超越次数等于 $|K^{\mathbf N}|$。

**b)** 先说明存在无限的 $K$-代数无关集。对素域 $P$ 用 a) 得 $P((X))/P$ 有无限超越次数。由于 $P[[X]]$ 生成它的分式域 $P((X))$，在 $P[[X]]$ 中取极大代数无关集，其基数必无限。这些系数属于 $P$ 的级数在 $K$ 上仍独立：一个有限多项式关系的 $K$-系数可写为有限个在 $P$ 上线性无关的元素的线性组合，逐级数系数比较会给出一个非零的 $P$-关系。

现令 $S$ 是题设的无限独立集，$T$ 为其全部系数。对 $u$ 的题设关系，置 $R=P(T\cup A)$。多项式 $g(s_1,\ldots,s_m,Y)$ 非零，因为 $s_1,\ldots,s_m$ 在 $K$ 上代数无关。若某个 $u$ 的系数 $c$ 在 $R$ 上超越，在 $K$ 的代数闭包 $\Omega$ 中可把 $c$ 扩充成 $\Omega/R$ 的一个超越基。对 $j\ge1$，固定其余基元素并送 $c\mapsto c^j$，所得有理函数域同构可延拓为 $\Omega$ 的 $R$-自同构，因为 $\Omega$ 分别代数于两边的基域。逐系数作用在 Laurent 级数上，它们固定 $s_i$ 和 $g$ 的系数，并将 $u$ 送到该非零多项式的彼此不同的根（由 $c^j$ 所在的系数区分），矛盾。故 $R(C(u))/R$ 代数。

若 $|S|<|K|$，则 $|P(T)|\le|S|$，因为每个级数只有可数多个系数，且 $S$ 无限。习题 1 的基数估计迫使 $K/P(T)$ 的超越次数无限（实际上是 $|K|$）。取其中无限个代数无关元 $t_i$，置 $w=\sum_{i\ge0}t_iX^i$。若 $w$ 在 $K(S)$ 上代数，刚证明的结论会使所有 $t_i$ 在某个 $P(T\cup A)$ 上代数，其中 $A$ 有限，这与其独立性矛盾。所以 $L\ne K((X))$。特别地，取 $S$ 为超越基时不可能有 $|S|<|K|$，故其势是 $|K|=|K^{\mathbf N}|$，得到所求。

---
