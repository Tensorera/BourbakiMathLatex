## 题面

¶ 设 A 是一个交换环，F 是整数集 I = [1, n]（其中 n ≥ 2）上的自由结合代数，而 X $_{i}$ (1 ≤ i ≤ n) 是相应的未定元，于是 F 在 A 上的一个典范基由乘积 X $_{i_1}$ X $_{i_2}$ … X $_{i_r}$ 组成，其中 (i $_{1}$ , …， i $_{r}$ ) 是 I 中元素的任意有限序列。

(a) 设 $C_{2}$ 表示换位子 $[X_{i}, X_{j}] = X_{i}X_{j} - X_{j}X_{i}$ （$1 \leqslant i < j \leqslant n$）的集合。设 $C_{m-1}$ 已有定义，$C_{m}$ 表示元素 $[X_{i}, P] = X_{i}P - PX_{i}$ 的集合，其中 $1 \leqslant i \leqslant n$ 而 P 取遍 $C_{m-1}$ 。设 U 是 F 中由 l 与诸 $C_{m}$ （$m \geqslant 2$）的并集生成的分次子代数。证明：对 $1 \leqslant i \leqslant n$ ，有 $[X_{i}, P] \in U$ 对所有 $P \in U$ （只需限于 P 是 $\bigcup_{m} C_{m}$ 中元素之积的情形，并对因子个数作归纳论证）。

(b) 从现在起设 A 是域。对每个整数 $m \geqslant 0$ ，设 $\mathbf{U}_m$ 是 U 中次数为 $m$ 的齐次元素所成的向量 A-空间（于是 $\mathbf{U}_0 = \mathbf{A}$ , $\mathbf{U}_1 = \{0\}$ ）；选取一组基 $\mathbb{R}_{m,1}, \ldots, \mathbb{R}_{m,d_m}$ （在 $\mathbf{U}_m$ 的每一个中），由 $\bigcup_{k\leqslant m}\mathbf{C}_k$ 中元素的乘积组成。对每个有序整数对 $(m,k)$ （满足 $m\geqslant 2,1\leqslant k\leqslant d_m$），设 $\mathbf{E}_{m,k}$ 是 U 中由诸 $\mathbb{R}_{p,j}$ （满足 $p > m$ 或 $p = m$ 且 $j\geqslant k$ ）生成的向量子 A-空间；证明 $\mathbf{E}_{m,k}$ 是 U 的一个双边理想，且若 $\mathbf{L}_{m,k}$ 是 F 中由 $\mathbf{E}_{m,k},\mathbf{L}_{m,k}$ 生成的左理想，则它是 F 的一个双边理想。

(c) 对于每一个多重指标 $\alpha = (\alpha_{1},\ldots ,\alpha_{n})\in \mathbf{N}^{n}$ ，我们记作

$$
\mathrm{X} ^ {\alpha} = \mathrm{X} _ {1} ^ {\alpha_ {1}} \mathrm{X} _ {2} ^ {\alpha_ {2}} \dots \mathrm{X} _ {n} ^ {\alpha_ {n}}.
$$

证明元素 $X^{\alpha}R_{m,k}$ ( $m > 0, l \leqslant k \leqslant d_{m}$ ）构成 F 在 K 上的一个基。（为证明这些元素构成向量空间 F 的一个生成系，请证明每个元素 $X_{i_{1}} \ldots X_{i_{r}}$ 都是它们的线性组合，对次数 r 作归纳。为看出 $X^{\alpha}R_{m,k}$ 线性无关，用反证法论证：考虑其中一个 $X_{i}$ ，并考察诸单项式 $X^{\alpha}$ （它们出现在 $X^{\alpha}R_{m,k}$ 之间的一个线性关系中）关于该变元的最大次数，再对此最大次数作归纳；为此，化归到 K 为无限的情形（必要时考虑 $F \otimes_{K} K'$ ，其中 $K'$ 是 K 的一个扩域），并注意到当 $X_{i} + \lambda$ 代换某个 $R_{m,k}$ 中的 $X_{i}$ （对某个 $\lambda \in K'$ ）时，元素 $R_{m,k}$ 保持不变）。

(d) 证明：双边理想 $\mathfrak{J}(\mathbf{F})$ ，即 $\mathbf{F}$ 中由换位子 $[u,v] = uv - vu$ （u、v 为 $\mathbf{F}$ 的元素）生成的理想，是诸 $\mathbf{U}_m$ （$m\geqslant 2$）之和；$\mathbf{F} / \mathfrak{J}(\mathbf{F})$ 同构于 $\mathrm{A}[\mathrm{X}_1,\dots ,\mathrm{X}_n]$ ，从而是一个整环。

(e) 证明代数 U 不是自由结合代数，方法是证明商 $\mathrm{U}/\Im(\mathrm{U})$ （其中 $\Im(\mathrm{U})$ 由 U 中元素的换位子生成）含有幂零元素 $\neq0$ 。（考虑 $z'$ ，即 $\mathrm{U}/\Im(\mathrm{U})$ 中元素 $z = [\mathbf{X}_{i}, \mathbf{X}_{j}]$ 的像；$z'^{2} \neq 0$ 但 $z'^{4} = 0$ 。）

## 解答

**(a)** $\operatorname{ad}X_i$ 是导子。它把 $C_m$ 中的每个生成元送到 $C_{m+1}$，且消去标量。对这些生成元的积应用 Leibniz 公式，知它保持 $U$。

**(b)** $U_0=K$，其余非零正次分量的次数至少为二。乘以标量保持 $E_{m,k}$，而乘以正次齐次元使次数严格超过 $m$，故 $E_{m,k}$ 是 $U$ 的双边理想。题面中令 $L_{m,k}$ 由 $E_{m,k}$ 生成。由 (a)，$\operatorname{ad}X_i$ 将这个空间送到次数大于 $m$ 的 $U$ 内，仍在 $E_{m,k}$。所以 $pX_i=X_ip-[X_i,p]$ 属于 $L_{m,k}$，对每个 $p\in E_{m,k}$ 成立。于是 $L_{m,k}$ 在每个 $X_i$ 的右乘下稳定，故为双边理想。

**(c)** 必须包括 $m=0$ 及 $R_{0,1}=1$，否则所列元素无法生成常数。先证明生成性。对含无序相邻字母的词，使用 $X_jX_i=X_iX_j+[X_j,X_i]$。交换项在字母数不变时减少逆序数，互换子项则把两个字母合入 $U$。再用 $pX_i=X_ip-[X_i,p]$ 把 $U$ 因子移到右侧；第二项减少一个外部字母，且仍由 (a) 留在 $U$。按外部字母数与逆序数归纳，得到所有词都是 $X^\alpha p$（$p\in U$）的线性组合。展开 $U$ 的各齐次基即得所列生成系。

独立性可直接引入中央不定元 $T_i$。代换 $X_i\mapsto X_i+T_i$ 固定所有迭代互换子和整个 $U$。若有有限关系 $\sum_\alpha X^\alpha p_\alpha=0$，在代换后的关系中取极大 $|\alpha|$ 所对应的 $T^\alpha$ 的系数，便得 $p_\alpha=0$。此系数只会由指数恰为 $\alpha$ 的同总次数项贡献。去掉最高次数后归纳，所有 $p_\alpha=0$。再用各 $R_{m,k}$ 的独立性，证明整个所列族是基。

**(d)** 交换化确实是 $K[X_1,\ldots,X_n]$，由自由结合代数的泛性质直接得到。该商杀掉所有正次 $p\in U$，因为它们由互换子生成。因此按 (c) 的基，核为
$$
\mathfrak J(F)=\sum_\alpha X^\alpha\left(\bigoplus_{m\ge2}U_m\right),
$$
其中正次部分要取在 $F$ 中的理想，不能仅取 $U_m$ 本身的和。例如 $X_i[X_i,X_j]$（$i<j$）在核中，却由 (c) 的独立性不在 $U$ 中。商是域上多项式环，因而是整环。

**(e)** 题给的幂零断言不成立。令 $X_i$ 作用为 $K[t]$ 上的形式微分，$X_j$ 作用为乘 $t$，其余变量作用为零。$[X_i,X_j]$ 在这表示中作用为恒等，所有三次及以上迭代互换子作用为零。因此 $U$ 的像只含标量算子，表示可通过 $U/\Im(U)$，而 $z'$ 在该商中的任意正次幂都映为 $1$。

事实上 $U$ 是自由结合代数。令 $L$ 为这些字母生成的自由 Lie 代数，则其泛包络代数为 $F$。由 Jacobi 恒等式，$[L,L]$ 由次数至少为二的迭代互换子张成，可用 $\operatorname{ad}[a,b]=[\operatorname{ad}a,\operatorname{ad}b]$ 把任意括号逐步写成逐个字母括入的形式。因此 $U$ 是 $[L,L]$ 在 $F$ 中生成的含幺子代数。Poincaré–Birkhoff–Witt 定理把 $\mathrm U([L,L])$ 识别为这一子代数，具体可将 $[L,L]$ 的基扩成 $L$ 的基。由 Shirshov–Witt 定理，域上的自由 Lie 代数的 Lie 子代数仍自由。因此 $[L,L]$ 的泛包络代数是其自由生成集上的自由结合代数。参见 [Bahturin、Kovács 和 Stöhr 对 Shirshov–Witt 定理的陈述](https://doi.org/10.1017/S0004972700034936)。

---
