## 题面

设 $\mathbf{E}$ 是一个域，$\mathbf{G}$ 是 $\mathbf{E}$ 的一个自同构群，而 $\mathbf{K}$ 是 $\mathbf{E}$ 的由在 $\mathbf{G}$ 下不变的元素组成的子域。

a) 证明：对 E 的每个在 G 的元素下稳定的子域 L，L 与 K 在 L ∩ K 上线性不相交。（考虑一个线性关系 $\sum_{j}\lambda_{j}x_{j}=0$ ，其中的元素 $x_{j} \in \mathbf{K}$ 在 $\mathbf{L} \cap \mathbf{K}$ 上线性无关，而 $\lambda_{j} \in \mathbf{L}$ 不全为零，且 $\lambda_{j} \neq 0$ 的个数尽可能地少。）

b) 若 $L \cap K$ 是 K 的某个自同构群的不变域，证明 L 是 $\mathrm{L}(\mathbf{K})$ 的某个自同构群的不变域。

## 解答

**a)** 若存在题设的线性关系，取非零系数最少的一个，并除以一个非零系数，使其为 $1$。对任意 $\sigma\in G$，将原式从作用 $\sigma$ 后所得的式子中相减；因 $L$ 稳定且该系数消失，最短性迫使每个 $\lambda_j$ 均被 $\sigma$ 固定。于是 $\lambda_j\in L\cap K$，与 $x_j$ 在此域上的无关性矛盾。

**b)** 令 $D=L\cap K$，选取不变域为 $D$ 的自同构群 $H\subseteq\operatorname{Aut}(K)$。由 a)，$L\otimes_D K$ 注入 $LK$，且其分式域正是 $LK$。所以 $H$ 经 $\operatorname{id}_L\otimes H$ 延拓为 $LK$ 的自同构群。记其不变域为 $P$，则 $L\subseteq P$、$P\cap K=D$，且 $K$ 在此群作用下稳定。将 a) 应用于这个作用可知 $K$ 与 $P$ 在 $D$ 上线性不相交。

任取 $z\in P$，可写 $z=(\sum_j l_jx_j)/(\sum_j m_jx_j)$，其中 $l_j,m_j\in L$，分母非零，且 $x_j\in K$ 在 $D$ 上线性无关（从原表达式用到的有限族中取一组基）。关系 $\sum_j(l_j-zm_j)x_j=0$ 的系数在 $P$ 中，故全为零。选取 $m_j\ne0$，得到 $z=l_j/m_j\in L$，从而 $P=L$。

---
