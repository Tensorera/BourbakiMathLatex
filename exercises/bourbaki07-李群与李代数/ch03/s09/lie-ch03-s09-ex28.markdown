## 题面

**第 28 题** ¶

(a) 设 k 是特征为 0 的交换域，L 是 k 上的 n 维李代数，$L_{1}$ 是一个 $(n-1)$ 维子代数，不含 L 的非零理想，且 $a_{0}$ 是 L 中不属于 $L_{1}$ 的元素。对于 $i=2,3,\ldots$，递归定义 $L_{i}$ 为所有 $x\in L_{i-1}$ 且满足 $[x,a_{0}]\in L_{i-1}$ 的元素组成的集合；记 $L_{i}=L$ 对于 $i\leqslant0$。证明 $[L_{0},L_{i}]\subset L_{i+j}$（对 $i+j$ 归纳），然后证明对于 $0\leqslant i\leqslant n$，$L_{i}$ 是 L 的余维为 i 的子代数（对 i 归纳）。

**(b)** 对于 0 < i < n，在 $L_{i}$ 中选取元素 $a_{i}$，使其不属于 $L_{i+1}$ 且满足 $[a_{0}, a_{i}] \equiv ia_{i-1} \pmod{L_{i}}$。证明，对按字典序排列的有序对 $(i, j)$ 归纳，对于 $0 \leqslant i < j < n$、$i + j - 1 < n$，有

$$
[ a _ {i}, a _ {j} ] \equiv (j - i) a _ {i + j - 1} (\mathrm{mod}. \mathrm{L} _ {i + j}).
$$

**(c)** 推出 L 或为 1 维，或为 2 维且非交换，或同构于 $\mathfrak{sl}(2,k)$。

**(d)** 设 A 是有限维实李代数。若 A 的子代数 B 存在满足 $B_{1} \supset B$ 且 dim $B_{1} = \dim B + 1$ 的子代数，则称 B 可扩张。记 $R'(A)$ 为 A 的所有不可扩张子代数的交。记 $R(A)$ 为 A 的最大理想，使其作为 A-模具有一个所有商模维数均为 1 的合成列。

证明 $\mathbf{R}'(\mathbf{A})$ 是 $\mathbf{A}$ 的特征理想。（注意 $\mathbf{R}'(\mathbf{A})$ 在 $\operatorname{Aut}(\mathbf{A})$ 下稳定。）

**(e)** 证明 $\mathbf{R}'(\mathbf{A})\supset \mathbf{R}(\mathbf{A})$，且 $\mathrm{R}'(\mathrm{A} / \mathrm{R}(\mathrm{A})) = \mathrm{R}'(\mathrm{A}) / \mathrm{R}(\mathrm{A})$。

**(f)** 证明若 B 是 A 的子代数，则 R'(B) ⊃ R'(A) ∩ B。

**(g)** 若 A 可解，则 $\mathrm{R}^{\prime}(\mathrm{A}) = \mathrm{R}(\mathrm{A})$。（根据 (e)，可假设 $\mathrm{R}(\mathrm{A}) = \{0\}$。设 $\mathrm{R}^{\prime}(\mathrm{A}) \neq \{0\}$。由 (d)，存在包含于 $\mathrm{R}^{\prime}(\mathrm{A})$ 中的 A 的极小非零理想 I。利用 (f) 及第 I 章 §5 定理 1 的推论 1，证明 dim I = 1，从而得到矛盾。）

**(h)** 设 P 是 $\mathrm{R}^{\prime}(\mathrm{A})$ 的根基，B 是 A 的半单子代数，且 $C = P + B$ 根据 (d) 是 A 的子代数。利用 (f)，证明相对于 P 的适当基，$ad_{P}B$ 可表示为三角形。推出 $[P, B] = \{0\}$。

$(k)$ R(A) 是 $\mathrm{R}'(\mathrm{A})$ 的根基。（使用 $(e)$、$(f)$、$(g)$、$(h)$ 以及 A 的 Levi 分解。）设 $\mathrm{R}'(\mathrm{A}) = \mathrm{R}(\mathrm{A}) \oplus \mathrm{T}$ 是 $\mathrm{R}'(\mathrm{A})$ 的 Levi 分解。根据 $(h)$，$\mathrm{R}'(\mathrm{A}) = \mathrm{R}(\mathrm{A}) \times \mathrm{T}$。于是 $\mathrm{R}(\mathrm{T}) = \{0\}$。将 $(c)$ 应用于 T 的单因子，推出 $\mathrm{T} = \{0\}$。因此已经证明 $\mathrm{R}(\mathrm{A}) = \mathrm{R}'(\mathrm{A})$。

**(l)** 设 G 是李代数为 A 的连通实李群。令 $\mathcal{S}(G)$ 为 G 的子群 N 的集合，其中存在具有下列性质的递减子群序列 $(\mathrm{N}_m, \mathrm{N}_{m-1}, \ldots, \mathrm{N}_0)$：$\mathrm{N}_m = \mathrm{N}$，$\mathrm{N}_0 = \{\varepsilon\}$，每个 $\mathrm{N}_i$ 都是 G 的正规连通李子群，且 $\dim \mathrm{N}_i / \mathrm{N}_{i-1} = 1$ 对所有 $i > 0$ 成立。证明，李代数为 R(A) 的 G 的积分子群 R(G) 是 $\mathcal{S}(G)$ 的最大元。（对 $\dim \mathrm{R(A)}$ 归纳。设 I 是 A 的 1 维理想，N 是 G 中相应的积分子群。对 N 取商。若 N 不闭，使用 § 6 的练习 21 (a)。）

**(m)** 若 G 的李子群 H 存在满足 $H_{1} \supset H$ 且 $\dim H_{1} = \dim H + 1$ 的李子群，则称 H 可扩张。记 $R'(G)$ 为 G 的所有不可扩张连通李子群的交。

设 B 是 A 的不可扩张子代数。证明 G 中相应的积分子群是闭的。（使用命题 5。）推出

$$
\mathrm{L} (\mathrm{R} ^ {\prime} (\mathrm{G})) \subset \mathrm{R} (\mathrm{A}).
$$

从而 $\mathrm{R}^{\prime}(\mathrm{G})\subset\mathrm{R}(\mathrm{G})$。

**(n)** 证明 $\mathrm{R}(\mathrm{G}) = \mathrm{R}'(\mathrm{G})$。（将其化归为 $\mathrm{R}'(\mathrm{G}) = \{e\}$ 的情形。然后使用 §6 的练习 22。）†

## 解答

**(a)** 题面的过滤公式应为 $[L_i,L_j]\subseteq L_{i+j-1}$，其中 $i,j\ge0$。特别地，$[a_0,L_i]\subseteq L_{i-1}$，这与 (b) 的首项一致。先证明过滤公式。两指标之一为零时，对 $L=ka_0+L_1$ 分别计算；$[L_1,L_i]\subseteq L_i$ 可和一般情形一起归纳：$[L_1,L_1]\subseteq L_1$，若已知 $[L_1,L_{i-1}]\subseteq L_{i-1}$，则 $[L_1,L_i]\subseteq L_{i-1}$，而它与 $a_0$ 的括号按 Jacobi 恒等式仍在 $L_{i-1}$。这里 $[[a_0,L_1],L_i]\subseteq[L,L_i]\subseteq L_{i-1}$，最后一式用 $L=ka_0+L_1$ 和正待加强的 $[L_1,L_i]\subseteq L_{i-1}$。对 $i,j\ge2$，先有 $[L_i,L_j]\subseteq L_{i+j-2}$，再由 Jacobi 和指标和较小的两项得 $[a_0,[L_i,L_j]]\subseteq L_{i+j-2}$，故按定义落在 $L_{i+j-1}$。尤其每个 $L_i$ 都是子代数。

由定义，$\operatorname{ad}a_0$ 诱导单射 $L_i/L_{i+1}\hookrightarrow L_{i-1}/L_i$。从 $\dim L/L_1=1$ 出发，相邻维数差至多为 $1$。若在降到零前有 $L_i=L_{i+1}$，此空间由 $a_0$ 和 $L_1$ 的伴随作用保持，便是包含于 $L_1$ 的非零理想，矛盾。所以每步降一维，$L_n=0$。

**(b)** 上述相邻商间的单射都是一维同构，从而可逐步归一化所选 $a_i$。记 $[a_i,a_j]$ 在 $L_{i+j-1}/L_{i+j}$ 中的系数为 $c_{ij}$。已有 $c_{0j}=j$。对括号作用 $\operatorname{ad}a_0$ 并比较首项，得到
$$
(i+j-1)c_{ij}=i c_{i-1,j}+j c_{i,j-1}.
$$
用 $c_{ii}=0$ 和反对称性，按字典序归纳代入得 $c_{ij}=j-i$。

**(c)** 若 $n\ge4$，则 $[a_2,a_{n-1}]\in L_n=0$。但对它作用 $\operatorname{ad}a_0$，按 (b) 得 $L_{n-1}$ 中的系数 $2(n-2)+(n-1)(n-4)=n(n-3)\ne0$，矛盾。若 $n=2$，由 $[a_0,a_1]\equiv a_0\pmod{L_1}$ 知非交换。若 $n=3$，有 $[a_1,a_2]=a_2$。取 $A_1=\tfrac12[a_0,a_2]$，则 $[A_1,a_2]=a_2$，且 $\operatorname{ad}A_1$ 在 $L_2,L_1/L_2,L/L_1$ 上的特征值依次为 $1,0,-1$。取在商中等于 $a_0$ 的 $-1$ 特征向量 $A_0$。由 Jacobi 知 $[A_0,a_2]$ 在 $0$ 特征空间中，且模 $L_2$ 等于 $2A_1$，故 $[A_0,a_2]=2A_1$。于是 $2A_1,a_2,-A_0$ 满足 $\mathfrak{sl}_2$ 的标准括号。

**(d)** 自同构保持可扩张性，故保持该交。对任意导子 $D$，$\exp(tD)$ 是自同构，对保持子空间的关系在 $t=0$ 微分，得 $D R'(A)\subseteq R'(A)$。特别取内导子即得理想性。

**(e)** 设 $0=I_0\subset I_1\subset\cdots\subset I_r=R(A)$ 是 $A$-模的全旗标。若不可扩张的 $B$ 不含 $R(A)$，取第一个 $I_j\not\subset B$，则 $B+I_j$ 是子代数且比 $B$ 多一维，矛盾。所有不可扩张子代数都包含 $R(A)$；对含它的子代数，由商对应可知可扩张性与其商的可扩张性等价，故取交得到第二式。

**(f)** 对 $B$ 的任一不可扩张子代数 $M$，在 $A$ 中逐次增加一维，直到一个不可扩张子代数 $M'$。在此链上与 $B$ 的交每步至多增加一维，所以由 $M$ 的不可扩张性，这些交恒为 $M$。于是 $R'(A)\cap B\subseteq M$，再对 $M$ 取交。

**(g)** 利用 (e) 可设 $R(A)=0$。若 $R'(A)\ne0$，在其中选 $A$ 的极小非零理想 $I$。它是不可约的实 $A$-模，且可解性使 $I$ 交换。由 Lie 定理复化可知 $\dim_{\mathbb R} I\le2$：一条复公共特征直线与其共轭的和来自实子模，故必为全空间。若维数为二，则有 $x\in A$ 在 $I$ 上具有非实特征值，否则公共特征直线给出实不变直线。取 $C=I+\mathbb Rx$。$\mathbb Rx$ 在 $C$ 中不可扩张，因为任何包含它的二维子代数都给出 $I$ 中的 $x$-不变直线。于是由 (f) 得 $I\subseteq R'(C)\subseteq \mathbb Rx$，矛盾。只剩 $\dim I=1$，但这又使 $I\subseteq R(A)$，矛盾。

**(h)** $P$ 是 $A$ 的理想，因为它是特征理想 $R'(A)$ 的根基，且 $P\cap B=0$。由 (f)，$P\subseteq R'(C)$。从 $B$ 在 $C=P+B$ 中作逐维扩张直到一个不可扩张子代数，它必包含 $P$，因而必须是 $C$。将这条链与 $P$ 相交，得到 $P$ 的 $B$-不变全旗标，故 $\operatorname{ad}_P(B)$ 可三角化。这个像既可解又是半单代数的商，故为零。

**(k)** 设 $Q$ 为 $A$ 的根基。因 $P$ 是 $A$ 的可解理想，$P\subseteq Q$。由 (f)、(g) 得 $P\subseteq R'(Q)=R(Q)$，故 $P$ 有 $Q$-不变全旗标。由 (h)，$A$ 的 Levi 子代数与 $P$ 交换，所以这条旗标也 $A$-不变，得到 $P\subseteq R(A)$。反向包含由 (e) 及 $R(A)$ 的可解性成立。对 $R'(A)$ 作 Levi 分解，(h) 使它成为 $R(A)\times T$。对 $T$ 的每个单因子 $S$，(f) 给出 $R'(S)=S$。但每个实单纯 Lie 代数都存在真不可扩张子代数：若它没有余维一子代数，取任一极大真子代数即可；若有，则由 (c) 它同构于 $\mathfrak{sl}_2(\mathbb R)$，其中 $\mathbb R(E-F)$ 的生成元对商空间的伴随作用没有实特征直线，故这条直线不可扩张。于是 $T=0$，$R'(A)=R(A)$。

**(l)** 先说明 $R=R(G)$ 闭。记其闭包的 Lie 代数为 $\mathfrak c$。$R$ 的伴随作用在 $A/R(A)$ 上平凡，故由连续性，闭包也一样。因此 $[A,\mathfrak c]\subseteq R(A)$，可把 $R(A)$ 的旗标通过中央的商 $\mathfrak c/R(A)$ 延长至 $\mathfrak c$。由极大性 $\mathfrak c=R(A)$；闭包连通，故即为 $R$。为构造闭正规子群的旗标，若 $R(A)\ne0$，从其旗标取一维理想。若它的积分子群不闭，由 §6 练习 21(a)，其闭包是 $R$ 中的中央环面，取其中一个闭的圆子群替代。对所得闭一维正规子群 $N$ 取商，$R(A)/L(N)=R(A/L(N))$，因为商中的全旗标可在 $L(N)$ 上方拉回。用归纳构造商群的旗标，再拉回即可。反之，$\mathcal S(G)$ 的任一旗标取 Lie 代数后是 $A$-模的全旗标，故其最大项包含于 $R(A)$，相应连通子群包含于 $R$。

**(m)** 若 $B$ 是不可扩张子代数，令 $H$ 为它的积分子群，$C=\overline H$。由命题 5，$B$ 是 $L(C)$ 的理想；若 $C\ne H$，则 $L(C)/B$ 有一条直线，其原像给出 $B$ 的一维扩张，矛盾。所以 $H$ 闭，且作为李子群不可扩张。取交再用 (k)，得到 $L(R'(G))\subseteq R(A)$，进而得到 $R'(G)^\circ\subseteq R(G)$。题面从此推出整个 $R'(G)\subseteq R(G)$ 并不成立，交可以有离散部分，反例见 (n)。

**(n)** 可成立的结论是 $R'(G)^\circ=R(G)$。设 $H$ 是不可扩张连通李子群。若 $H$ 不含 $R(G)$，取 (l) 的旗标中第一项 $N_i\not\subset H$，对 $N_{i-1}$ 作商；此时 $N=N_i/N_{i-1}$ 是一维闭正规子群，而 $H$ 仍闭且不可扩张。若 $HN$ 闭，它就给出 $H$ 的一维扩张。若 $HN$ 不闭，由 §6 练习 22，$N$ 在 $C=\overline{HN}$ 中中央（此闭包连通）。故 $H$ 在 $HN$ 中正规，且由闭性在 $C$ 中也正规。$C/H$ 有稠密的一参数子群，因此是非平凡连通交换李群，其中任一闭一维李子群的原像给出 $H$ 的一维扩张，矛盾。所以 $R(G)\subseteq R'(G)$，再用 (m) 得单位分支等式。

原题整体等式的反例是 $G=\mathrm{SL}_2(\mathbb R)$。这里 $R(A)=0$，而真不可扩张连通子群恰为各个椭圆型的一维环面。事实上，零子代数及任何二维子代数有一维扩张；任一非椭圆型的非零元素的实矩阵都有实特征直线，因而其张成的子代数包含于稳定该直线的二维子代数。椭圆型直线没有二维扩张，因为其伴随作用在商平面上没有实特征直线。椭圆型环面都共轭于 $\mathrm{SO}_2(\mathbb R)$，所以都含 $\{I,-I\}$。于是 $R'(G)$ 至少包含这个二阶群，严格大于 $R(G)=\{I\}$。

---
