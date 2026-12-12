## 题面

**第 4 题** ¶

令 X 是有限集，令 $\hat{\mathbf{L}} = \hat{\mathbf{L}}(\mathbf{X})$。在 $\hat{\mathbf{L}}$ 上赋予 Hausdorff 复合律 $(a, b) \mapsto a \uplus b$，并简记为 $a.b$。若 $t \in \mathbf{K}$、$a \in \hat{\mathbf{L}}$，则记 $a^t = t a$。

**(a)** 令 $\mathcal{H}$ 是关于 X 的 Hall 集。若 $m \in \mathcal{H}$，令 $m_{\mathrm{L}}$ 表示李代数 $\mathrm{L}(\mathrm{X})$ 中相应的元素（§2，第 11 号），令 $m_{\mathcal{H}}$ 表示群 $\hat{\mathrm{L}}$ 的基本交换子，它由 $m$ 定义（§5，第 4 号，注）。若 $m$ 的长度为 $l$，证明 $m_{\mathcal{H}} = m_{\mathrm{L}} + \mu$，其中 $\mu$ 的滤过次数 $\geqslant l + 1$（对 $l$ 作归纳）。推出每个元素 $w$ 都属于群 $\hat{\mathrm{L}}$，并且能唯一地写成

$$
w = \prod_ {m \in \mathcal {H}} m _ {\mathcal {H}} ^ {\alpha (m)},
$$

其中 $\alpha(m) \in \mathbf{K}$，且该乘积在拓扑群 $\hat{\mathbf{L}}$ 中收敛。

**(b)** 令 $\mathbf{P}$ 为素数集合，令 $c$ 为满足 $\geqslant 1$ 的整数。令 $\mathbf{K} = \mathbf{Q}$。证明群 $\hat{\mathbf{L}} / \hat{\mathbf{L}}_c$ 可识别为 $\mathbf{P}$-包络 $\mathrm{F}_{\mathbf{P}}^{c}$，其所包络的群为 $\mathrm{F}^c = \mathrm{F}(\mathrm{X}) / \mathrm{C}^c\mathrm{F}(\mathrm{X})$，参见~§ 5，习题 6。

**(c)** 取 X 为含两个元素 $\{U, V\}$ 的集合。证明存在两个由有理数组成的族 $\alpha(m)$、$\beta(m)$，使得

$$
\mathrm{U} + \mathrm{V} = \prod_ {m \in \mathcal {H}} m _ {\mathcal {H}} ^ {\alpha (m)}
$$

$$
[ \mathrm{U}, \mathrm{V} ] = \prod_ {m \in \mathcal {H}} m _ {\mathcal {H}} ^ {\beta (m)}.
$$

例如

$$
\begin{array}{c} \mathrm{U} + \mathrm{V} = \mathrm{U}. \mathrm{V}. (\mathrm{U}, \mathrm{V}) ^ {- \frac {1}{2}} \dots \\ {} [ \mathrm{U}, \mathrm{V} ] = (\mathrm{U}, \mathrm{V}) \dots \end{array}
$$

**(d)** 令 g 是带有 Hausdorff 群律的幂零李 Q-代数，令 u、v 属于 g。证明

$$
u + v = \prod_ {m \in \mathcal {H}} m _ {\mathcal {H}} (u, v) ^ {\alpha (m)}
$$

$$
[ u, v ] = \prod_ {m \in \mathcal {H}} m _ {\mathcal {H}} (u, v) ^ {\beta (m)},
$$

其中 $\alpha$ 和 $\beta$ 是上面定义的有理数族（“Hausdorff 公式的逆”）。（使用连续同态 $\phi\colon\hat{L}\to\mathfrak{g}$，满足 $\phi(U)=u$、$\phi(V)=v$，并注意到它对于 Hausdorff 群律也是同态。）

**(e)** 令 G 是无挠可除幂零群（即 P-无挠且 P-可除）。若 $u \in G$、$t \in Q$，则 $u^{t}$ 已定义（$\S 4$，习题 16）。若 $u \in G$、$v \in G$，则用上面的 (d) 中的公式定义 $u + v$ 和 [u, v]。证明这样 G 具有幂零李 Q-代数结构，且相应的 Hausdorff 律就是 G 上给定的群律（当 G 是群 $F_{P}^{c}$ 时验证这些断言，参见~(b)），再利用从 $F_{P}^{r}$ 到 G 的同态将其推广到一般情形。

令 $f$ 是从 $G$ 到无挠可除幂零群 $G'$ 的映射。证明 $f$ 是（群）同态，当且仅当它是李代数同态。（因此，Hausdorff 律在幂零李 $\mathbf{Q}$-代数范畴与无挠可除幂零群范畴之间定义了一个同构。）

## 解答

**(a)** 在完成包络代数中，$\exp$ 将 Hausdorff 乘法变为普通乘法。若 $a,b$ 的滤过阶分别至少为 $i,j$，则群交换子 $(a,b)=a^{-1}b^{-1}ab$ 的首项在次数 $i+j$，等于相应的李括号。因为其指数减 $1$ 为
$$
e^{-a}e^{-b}(e^a e^b-e^b e^a),
$$
后式在该阶的项正由 $a,b$ 各一次给出，而取对数不改变首项。按 Hall 字的左右因子归纳，得到 $m_{\mathcal H}=m_{\mathrm L}$ 加至少高一次的项。又 $m_{\mathcal H}^{t}=t m_{\mathcal H}$，其首部乘以 $t$。现在依次在每个次数 $i$，用长度 $i$ 的 Hall 基唯一展开未收集余项的首部，然后以相应基本交换子的有序幂乘积提升。每次将余项提高至少一次，且每层因 $X$ 有限只涉及有限个因子。完备性给出收敛，逐阶首部的唯一性给出全部指数唯一。

**(b)** 此处为与 $\mathbb Q$ 相应的情形，取 $P$ 为全体素数。将自由群生成元送到 $\widehat L/\widehat L_c$ 的相同字母。此映射在关联分次上将每个基本交换子送到相同 Hall 基元（由 (a)），限制 $F^c$ 的整数坐标到有理坐标，故在有限滤过上单射。目标群类小于 $c$，且 $s$ 次幂就是线性乘以 $s$，故无挠可除。由 (a) 的有限 Hall 收集，每个元素是这些整数基本交换子的有理幂之积，而这些有理幂全属于其饱和。饱和是子群，故整个群是该整数群的饱和，从定义即为其 $P$-包络；由唯一性得所述识别。

**(c)** 对 $\widehat L_\mathbb Q(U,V)$ 中的 $U+V$ 和 $[U,V]$ 应用 (a)，得到各自唯一的有理指数族。取 $U<V$。$U.V$ 与 $U+V$ 的差在二次首项为 $\tfrac12[U,V]$，由 $H$ 的二阶项知。因此补偿的第一个交换子指数为 $-1/2$；而 $[U,V]$ 本身的二次坐标是 $1$，由 (a) 可用 $(U,V)$ 起始。其余因子阶更高，给出所列例式。

**(d)** 若 $\mathfrak g$ 的类小于 $c$，自由映射 $U\mapsto u,V\mapsto v$ 延拓为从 $\widehat L/\widehat L_c$ 到 $\mathfrak g$ 的李同态，也是相应 Hausdorff 群同态，并且线性映射保持有理幂。将 (c) 的截断等式施加此映射，得到两条公式。所有长度至少 $c$ 的项都消失，所以这些公式的求值为有限乘积。

**(e)** 任取 $G$ 的幂零类上界，选 $c$ 大于它。用 (d) 的群表达式定义加法、括号，以 $u^t$ 定义有理数乘法。在自由包络 $F_P^c$ 中，由 (b)、(d)，这些正是 $\widehat L/\widehat L_c$ 的正常李运算，原群律也正为 Hausdorff 律。任意有限多个 $G$ 中元素可用自由群的相应生成元映入，且由包络的泛性质，该映射延拓至 $F_P^c$；同态自动保持有理幂，因为根唯一。因此每条李代数公理及类上界、Hausdorff 律恒等式均可从自由包络对相应元素代入得到。这证明所得结构。任意群同态都会保持有理幂与这些公式，因而是李同态。反过来，李同态按有限 Hausdorff 级数保乘法，即为群同态。两构造在运算及同态上互逆。

---
