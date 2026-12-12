## 题面

**第 10 题** ¶

设 k 是域，L 是无限集，A 是多项式环 $k[X_{\lambda}]_{\lambda \in L}$。若 $k_{0}$ 是 k 中所含的素域，用 b 表示 k 在 $k_{0}$ 上的一个超越基的基数，并记 $c = \text{Card}(L)$。

**(a)** 对 A 的每个理想 a，证明存在 a 的一个生成系 S，使 $\operatorname{Card}(S) \leqslant c$。（对 L 的有限子集 J，考虑 a 与子环 $k[X_{\lambda}]_{\lambda \in J}$ 的交。）

**(b)** 设 $c < b$。证明：若 $m$ 是 $A$ 的一个极大理想，则 $A / m$ 是 $k$ 的代数扩张。（设 $K$ 是 $k$ 的在 $k_0$ 上由 $m$ 的一个基数 $\leqslant c$ 的生成系中诸多项式的系数生成的子域；设 $m_0 = m \cap K[X_\lambda]_{\lambda \in L}$，于是 $m = m_0 \otimes_k k$，且

$$
\mathrm{A} / \mathfrak {m} = (\mathrm{K} [ \mathrm{X} _ {\lambda} ] _ {\lambda \in \mathrm{L}} / \mathfrak {m} _ {0}) \otimes_ {\mathrm{K}} k.
$$

最后注意，存在从 $K[X_{\lambda}]_{\lambda \in L}/m_{0}$ 的分式域到 k 的一个代数闭包上的 K-同构。）由此推出，此时 A 是 Jacobson 环（利用习题 8）。

**(c)** 设 $b < c$；则 $\operatorname{Card}(k) \leqslant c$，从而存在双射 $\lambda \mapsto \xi_{\lambda}$，把一个子集 $L'$（$L$ 的）映到 $k$ 上，且 $L'$ 在 $L$ 中的余集非空。设 $\lambda_0 \in L - L'$；证明存在一个 $k$ -同态 $u$，它把 $A$ 映到有理函数域 $k(Y)$ 的一个子域上，使得 $u(X_{\lambda_0}) = Y$，

$$
u (\mathbf {X} _ {\lambda}) = 1 / (\mathbf {Y} - \xi_ {\lambda})
$$

（$\lambda \in \mathbf{L}'$），且 $u(\mathbf{X}_{\lambda}) = 0$（对 $\lambda \in \mathbf{L} - (\mathbf{L}' \cup \{\lambda_0\})$）；若 $\mathfrak{m}$ 是 $u$ 的核，则 $\mathbf{A} / \mathfrak{m}$ 因此不是 $k$ 的代数扩张。

**(d)** 在与 (c) 相同的假设下，证明 A 不是 Jacobson 环。（注意存在不是 Jacobson 环的 k-代数 B（例如局部环），使 $\operatorname{Card}(B) = b$。）

## 解答

**(a)** 对每个有限 $J\subset L$，取 $\mathfrak a\cap k[X_\lambda:\lambda\in J]$ 的有限生成系（有限变量多项式环 Noether）。这些生成系的并生成 $\mathfrak a$，因为每个多项式只用到有限个变量。$L$ 的有限子集有 $c$ 个，故该并的基数不超过 $c$。

**(b)** 取包含上述生成系全部系数的域 $K\subset k$，由它们在素域上生成，故 $\operatorname{trdeg}_{k_0}K\le c$。令 $D=K[X_\lambda]/\mathfrak m_0$，其中 $\mathfrak m_0=\mathfrak m\cap K[X_\lambda]$。所选生成系已在该子环，故 $\mathfrak m$ 是 $\mathfrak m_0$ 的扩张，且
$D\otimes_K k\simeq A/\mathfrak m$ 是域。于是 $D$ 也是域：任一非零元生成的理想经忠实平坦的标量扩张成为全环，故它本已是全环。$D/K$ 的超越次数不超过 $c$，而由 $b>c$ 及超越次数在域塔中的加法，$\operatorname{trdeg}_K k=b$。故可将 $D$ 的一组超越基送到 $k$ 中的代数无关元素，再将余下的代数扩张嵌入 $\bar k$，得到 $K$-嵌入 $D\hookrightarrow\bar k$。它诱导 $D\otimes_Kk\to\bar k$，源为域故单射，所以 $A/\mathfrak m$ 代数于 $k$。

对在 $A$ 上再加一个变量的多项式环，变量基数仍为 $c$；故其每个极大理想的剩余域也代数于 $k$。其中 $A$ 的像是包含 $k$ 的子代数，因代数性而为域，即极大理想收缩为极大。由习题 8 得 $A$ 为 Jacobson 环。

**(c)** 因 $k$ 在以 $b$ 个变量生成的素域扩张上代数，有 $\operatorname{Card}k\le\max(b,\aleph_0)\le c$，因而可为各 $\xi\in k$ 选不同的下标并留下 $\lambda_0$。题列代换确实定义 $k$-同态，像为 $k[Y,(Y-\xi)^{-1}:\xi\in k]$。然而除非 $k$ 代数闭，这个像并非域：高次不可约因子仍非单位，所以按字面指定所有剩余变量为零并不能得到所称极大核。若 $k$ 代数闭，题列代换本身就映满 $k(Y)$。

对一般 $k$，用一个变量对应每个首一不可约多项式 $P\in k[Y]$（其总数至多 $c$，并可另外留下 $\lambda_0$）；令它映为 $P(Y)^{-1}$，并令 $X_{\lambda_0}\mapsto Y$。这保留题列所有线性多项式的分配，同时使每个非零多项式都可逆。故新同态映满 $k(Y)$，核为极大理想，商超越于 $k$。

**(d)** 取 $B=k[Y]_{(Y)}$。它的基数至多 $\max(\operatorname{Card}k,\aleph_0)\le c$，因此可用 $A$ 的变量映到一个生成 $B$ 的族，得到满射 $A\to B$。$B$ 是非域的局部整环，零理想不是其极大理想的交，所以它不是 Jacobson 环。因 Jacobson 性传给商，$A$ 也不是 Jacobson 环。题示并不需要等式 $\operatorname{Card}B=b$，基数至多 $c$ 就已足够。

---
