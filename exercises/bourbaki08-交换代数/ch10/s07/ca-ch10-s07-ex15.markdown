## 题面

**第 15 题** ¶

设 $k$ 为特征 $p > 0$ 的完全域，$(\mathrm{T}_{n})_{n \in \mathbf{N}}$ 为一个未定元族，K 为域 $k((\mathrm{T}_{n})_{n \in \mathbf{N}})$。设 $\Lambda$ 为形式幂级数环 $\mathrm{K}[[\mathrm{X},\mathrm{Y}]]$ 的由 $\mathrm{K}^{p}[[\mathrm{X},\mathrm{Y}]]$ 与 K 生成的子环。环 A 是维数 2 的 Noether 正则局部环，其完备化为 $\mathrm{K}[[\mathrm{X},\mathrm{Y}]]$。对每个整数 $n$，用 $p_{n}$ 表示 A 的元素 $\mathrm{X} - \mathrm{T}_{n}\mathrm{Y}$，$q_{n}$ 表示乘积 $p_{0} \ldots p_{n}$，并令 $c = \sum_{n \in \mathbf{N}} q_{n}\mathrm{T}_{n}$。用 B 表示 $\mathrm{K}[[\mathrm{X},\mathrm{Y}]]$ 的由 $c$ 生成的子 A-代数。

**a)** 设 $n$ 为整数 $> 0$，$\mathfrak{p}$ 为 $B$ 的一个包含 $p_n$ 的高度 1 的素理想。证明环 $B_{\mathfrak{p}}$ 不是正规的（对每个整数 $m$，令 $c_m = (c - \sum_{i=0}^{m-1} q_i T_i)/q_m$，将证明 $B_{\mathfrak{p}} = A_{A p_n}[c_{n-1}]$，于是 $c_n$ 不属于 $B_{\mathfrak{p}}$，而 $c_n^p$ 属于 $A$）。

**b)** 由此推出：B 中使环 $B_{p}$ 正则的素理想 p 所成的集合不包含 Spec(B) 的任何非空开子集（注意 B 是忠实平坦 A-模）。

## 解答

将 $K$ 读为无限族未定元的有理函数域 $k(T_n:n\ge0)$，其中诸 $T_n$ 是 $p$-基。$A$ 的性质由 §6 习题 7(b) 得出。对每个 $m$，题给的分式实际是幂级数
$$
c_m=\sum_{i\ge m} (p_{m+1}\cdots p_i)T_i.
$$
它的 $p$ 次幂属于 $K^p[[X,Y]]\subset A$。而 $c_m\notin\operatorname{Frac}A$：若其为 $A$ 中元素的比，分子分母的全部系数可放进同一个有限于 $K^p$ 的子域 $L$。忠实平坦的系数扩张使该比若为幂级数，已属于 $L[[X,Y]]$。但令 $Y=0$ 后，幂级数的系数为 $T_m,T_{m+1},\ldots$，不可能全部在同一有限 $L$ 内。特别 $c_0\notin\operatorname{Frac}A$，且 $c=p_0c_0$，故 $c$ 的极小多项式次数为 $p$。

**a)** 每个 $(p_n)$ 是不同的高度一素理想：代 $X=T_nY$ 的核可在含 $T_n$ 的有限系数域上用首一线性除法计算，商嵌入 $K[[Y]]$。置 $R=A_{(p_n)}$，它是 DVR。所有 $i<n$ 的 $p_i$ 都在 $R$ 中可逆，因此
$$
R[c]=R[c_{n-1}]=R[p_n c_n]
$$
（$c_{n-1}=T_{n-1}+p_nc_n$）。因 $(p_n c_n)^p=p_n^p c_n^p\in R$，且 $c_n$ 的分式域次数为 $p$，这个代数在 $R$ 上以 $(p_n c_n)^i$（$0\le i<p$）为基。模 $p_n$ 是剩余域上的 $k_R[W]/(W^p)$，只有一个极大理想。有限整扩张的各极大理想在 $R$ 的极大理想上方，故 $R[c]$ 局部，正是 $B_\mathfrak p$。而 $c_n$ 是其分式域中的整元，由该基知其一次基系数为 $1/p_n$，所以不在环内。故此局部环不正规。

**b)** $c^p\in A$ 且其极小多项式次数为 $p$，故 $B=A[c]$ 是秩 $p$ 自由、忠实平坦的 $A$-模。若 $0\ne b\in B$，则 $b^p\in A$ 且非零。若 $b$ 落入每个上述高一素点，则 $b^p$ 在 $A$ 中被无限多个不同的素元 $p_n$ 整除，和 Noether 正则局部整环的唯一分解性矛盾。故每个非空基本开集都含有某个 a) 的点。那些局部环不正规，因而不正则，所以正则点集不含任何非空开集。

---
