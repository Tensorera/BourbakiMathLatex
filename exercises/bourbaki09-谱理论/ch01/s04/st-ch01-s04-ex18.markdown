## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 A 为交换幺 Banach 代数。

**a)** 对 A 的元素的任何有限族 I，设 S(I) ⊂ C$^{I}$ 为 I 的联合谱。若 I′ 是 I 的扩张，则典范投射 pr$_{I,I'}$：从 C$^{I'}$ 到 C$^{I}$ 上的投影，满足 pr$_{I,I'}$(S(I′)) = S(I)，从而得到 $\varphi_{II'}$：从 $\mathcal{O}(S(I))$ 到 $\mathcal{O}(S(I'))$ 中的单射态射。设 $\mathcal{O}(X(A))$ 为诸 $\mathcal{O}(S(I))$ 关于诸 $\varphi_{II'}$ 的归纳极限（我们用 A × N 的有限子集来标记 A 的元素的有限族）。典范映射

$$
\varphi_ {\mathrm{I}} \colon \mathcal {O} (\mathrm{S} (\mathrm{I})) \longrightarrow \mathcal {O} (\mathrm{X} (\mathrm{A}))
$$

都是单射的。

我们将给 $\mathcal{O}(\mathrm{X(A)})$ 赋以诸 $\mathcal{O}(\mathrm{S(I)})$ 的拓扑的归纳极限拓扑。对每个 $a \in \mathrm{A}$，$\mathrm{S}(a) \subset \mathbf{C}$ 在 C 中某邻域内的坐标函数定义了 $z_a$ 的一个元素 $\mathcal{O}(\mathrm{X(A)})$。

**b)** 连续满射 $\mathsf{X}(\mathsf{A}) \to \mathsf{S}(\mathsf{I})$ 定义了连续态射 $\mathcal{C}(\mathsf{S}(\mathsf{I})) \to \mathcal{C}(\mathsf{X}(\mathsf{A}))$。态射 $\mathcal{O}(\mathsf{S}(\mathsf{I})) \to \mathcal{C}(\mathsf{S}(\mathsf{I})) \to \mathcal{C}(\mathsf{X}(\mathsf{A}))$ 定义了一个连续态射：

$$
\varphi \colon \mathcal {O} (\mathrm{X} (\mathrm{A})) \longrightarrow \mathcal {C} (\mathrm{X} (\mathrm{A})).
$$

这个态射一般不是单射的。

**c)** 存在唯一的从 $\psi$ 到 A 的连续保单位元态射 $\mathcal{O}(\mathsf{X}(\mathsf{A}))$，使对一切 $\psi(z_a) = a$ 有 $a \in \mathsf{A}$。（利用 I，第 51 页的定理 1。）它与 Gelfand 变换的复合是 $\varphi$。

**d)** 设 E 为分离局部凸空间，U 为 E 的弱开子集，$f: U \to C$ 为一个函数。若对每个 $u \in U$，存在 u 的一个弱开邻域 $V_u$、E 中余维数有限的闭向量子空间 $F_u$、以及 $g_u$ 上的全纯函数 $p_u(V_u)$（其中 $p_u$ 表示 E 到 $E/F_u$ 上的典范映射），使得 $f|V_u = g_u \circ p_u$，则称 f 是弱全纯的。

证明：若 $f$ 弱全纯，且 K 是 U 的一个弱紧子集，则存在 K 在 U 中的一个弱开邻域 $V_K$、E 中余维数有限的闭向量子空间 $F_K$、以及 $g_K$ 上的全纯函数 $p_K(V_K)$，使得 $f|V_K = g_K \circ p_K$，其中 $p_K$ 是 E 到 $E/F_K$ 上的典范映射。

**e)** 证明 $\mathcal{O}(\mathsf{X}(\mathsf{A}))$ 是诸 $\mathcal{O}(\mathsf{S})$ 的归纳极限，其中 S 取遍 A 的对偶中 $\mathsf{X}(\mathsf{A})$ 的弱开邻域所成的集合，而 $\mathcal{O}(\mathsf{S})$ 表示 S 上弱全纯函数所成的代数，赋以紧收敛拓扑。

## 解答

**a)** $S(I)$ 是全体特征的坐标值集合，所以坐标投影满足 $p(S(I'))=S(I)$。取拉回得到芽态射。若拉回后的芽为零，它在 $S(I')$ 的某开邻域中全零；坐标投影是开映射，故原函数在投影所得的 $S(I)$ 开邻域中为零。这证明转换态射单射，也证明各结构映射单射。

**b)** $X(A)\to S(I)$ 连续满射，所以拉回对一致范数等距。每个阶段的复合均连续，且与转换态射相容，由归纳极限得 $\varphi$。例如 $A=\mathbb C[\epsilon]/(\epsilon^2)$，$\epsilon$ 的谱为 $\{0\}$。坐标芽 $z_\epsilon$ 由 a) 知在归纳极限中非零，但所有特征在 $\epsilon$ 上取零，故其 $\varphi$ 像为零。

**c)** 各有限元组的全纯演算由 I 第 51 页定理给出，与增加坐标相容，故在归纳极限上定义 $\psi$，并满足指定的坐标取值。为见唯一性，取定义在 $U\supset S(I)$ 的任一代表 $h$。由该定理证明中的包络引理（I 第 70 页），可扩大到 $I'$，使 $S(I')$ 的多项式凸包落在拉回的定义域内。于是 Oka–Weil 定理在该凸包的芽拓扑中用多项式逼近 $h$ 的拉回。任一连续态射若在坐标上取指定值，则在这些多项式上已确定，故在该芽上也唯一。对任一特征 $\chi$，全纯演算与 $\chi$ 相容，故 $\mathcal G\psi=\varphi$。

**d)** 对每个 $u\in K$，在所给 $V_u$ 中取一个包含 $u$ 的基本弱开柱状集。有限多个这样的柱状集覆盖 $K$。取共同闭有限余维子空间 $F_K$，为这些柱状集所用有限个线性泛函之核与各自 $F_u$ 的交。设 $p:E\to E/F_K$。每个选定柱状集都是某个开集 $W_j$ 的全原像；各局部表达均可经 $p$ 分解成 $W_j$ 上的全纯函数。若两个 $W_j$ 相交，其任一点的原像在两个柱状集内，故两个表达同值。于是这些函数拼成 $\bigcup_jW_j$ 上的全纯函数；取 $V_K=p^{-1}(\bigcup_jW_j)$ 即得。

**e)** 照印本的两种归纳极限定义，结论一般不成立。最直接的反例是索引含 $0\in A$：在 $\mathcal O(S(0))=\mathcal O(\{0\})$ 中，坐标芽 $z_0$ 非零，由 a) 它在左边仍非零；而拉回到 $A'$ 后，$\lambda\mapsto\lambda(0)$ 恒零。故自然态射到右侧不可能单射。

其代数版本可按下述方式修正：将左侧的有限元组空间换成有限维子空间 $D\subset A$ 的对偶 $D^*$，即只取有限评价映射的线性像内的相对全纯芽。这时有限维满射 $A'\to D^*$ 使拉回单射，d) 说明每个弱全纯芽来自这样的有限商，得到自然代数同构。

若还要求与印本所给的紧收敛归纳极限拓扑相同，有限维相对版本也需进一步修正拓扑。取无限维 Banach 代数 $A$ 及 $\chi_0\in X(A)$。在有限商芽的归纳极限上，对 $\chi_0$ 处的一阶微分再施以任一代数线性泛函 $L:A\to\mathbb C$，得到连续泛函：在每个有限阶段，一阶微分只在有限维 $D$ 中取值。然而从 $A$ 的范数空间到右侧归纳极限，$a\mapsto(\lambda\mapsto\lambda(a))$ 连续，因为它先进入 $\mathcal O(A')$ 的紧收敛拓扑，而每个弱星紧集在 $A'$ 中范数有界（由一致有界原理）。若自然代数同构也是拓扑同构，两映射合成便使所有代数线性泛函 $L$ 都范数连续，这在无限维时不成立。

---
