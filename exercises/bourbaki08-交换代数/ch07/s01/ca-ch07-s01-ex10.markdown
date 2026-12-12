## 题面

**第 10 题**

设 A 是 Krull 整环，K 是它的分式域，L 是包含 K 的域，$(\mathbf{B}_{\alpha})$ 是包含 A 且含于 L 的 Krull 整环的一个右定向族，使得分式域 $L_{\alpha}$ （ $B_{\alpha}$ 的）是 K 的有限代数扩张，且 $B_{\alpha}$ 是 A 在 $L_{\alpha}$ 中的整闭包。对 A 的每个本性赋值 v 与每个 $\alpha$ ，令 $e_{\alpha}(v)$ 为 $B_{\alpha}$ 上扩张 v 的诸赋值的分歧指数之和。证明：为使诸 $B_{\alpha}$ 之并是 Krull 整环，当且仅当对 A 的每个本性赋值 v，诸 $e_{\alpha}(v)$ 组成的集有界。

## 解答

记 $B=\bigcup_\alpha B_\alpha$、$F=\bigcup_\alpha L_\alpha$。这是整环与其分式域，且 $B$ 为 $A$ 在 $F$ 中的整闭包：属于 $F$ 的任一元都可在包含它的有限层检验其对 $A$ 的整性。对 $A$ 的高度一素理想 $\mathfrak p$，有限层中位于 $\mathfrak p$ 上的素理想都高为一，且相应本性赋值正是 $v_{\mathfrak p}$ 的全部延拓（第 8 节命题 12）。

先假设给定 $\mathfrak p$ 的各 $e_\alpha(v_{\mathfrak p})$ 由 $M$ 界定。$B$ 中位于 $\mathfrak p$ 上的素理想至多 $M$ 个：若选出 $M+1$ 个，可在同一个有限层用有限多个元素区分它们的收缩，从而在那里有 $M+1$ 个分支，与分歧指数和的上界矛盾。对每个这样的 $\mathfrak P$，有
$$
B_{\mathfrak P}=\bigcup_\alpha (B_\alpha)_{\mathfrak P\cap B_\alpha}.
$$
这是相容的离散赋值环的并。相容性来自上层赋值环在下层的限制包含下层的离散赋值环，且其中心为下层的非零极大理想，所以两者相等。把各层延拓赋值归一到与 $v_{\mathfrak p}$ 在 $K$ 上相等，则其值群为 $\tfrac1e\mathbb Z$，其中 $e\le M$。故并的值群嵌于 $\tfrac1{M!}\mathbb Z$，仍为离散群。因此 $B_{\mathfrak P}$ 为离散赋值环。

对所有 $\mathfrak p,\mathfrak P$ 取这些局部环的交，所得正是 $B$。若 $x\in F\setminus B$，取含它的层 $L_\alpha$，在 $B_\alpha$ 的 Krull 表示中有一个高度一素理想使它赋值为负。该素理想位于某个高度一 $\mathfrak p$ 上，由整扩张上升到 $B$ 的 $\mathfrak P$，而相应赋值在该层仍为负。至于有限性，取 $0\ne x\in B$ 的一个首一整方程，取非零常数项 $a_0\in A$。若某个所列赋值在 $x$ 上为正，则由方程在 $a_0$ 上也为正。只有有限个本性 $\mathfrak p$ 含 $a_0$，且各自只有有限个 $\mathfrak P$。故得到有限特征，$B$ 为 Krull 环。

反过来设 $B$ 是 Krull 环。每个 $\mathfrak P$ 位于高度一 $\mathfrak p$ 上必高为一：若有严格夹在 $(0)$ 和 $\mathfrak P$ 间的素理想，整扩张中同收缩素理想不可比，故其收缩也会严格夹在 $(0)$ 和 $\mathfrak p$ 间，矛盾。所有这些 $\mathfrak P$ 都含 $\mathfrak p$ 的任一固定非零元素，故由 Krull 性只有有限个。令其本性归一赋值在 $K$ 上为 $e_{\mathfrak P}v_{\mathfrak p}$，其中 $e_{\mathfrak P}$ 为正整数（限制的赋值环为 $A_{\mathfrak p}$）。有限层的每个分支都可向上提到其中一个 $\mathfrak P$，而该层的分歧指数不超过 $e_{\mathfrak P}$：相应值群是 $\mathbb Z$ 中包含 $e_{\mathfrak P}\mathbb Z$ 的子群。对不同有限层分支可选不同提升，故
$e_\alpha(v_{\mathfrak p})\le\sum_{\mathfrak P}e_{\mathfrak P}$，一致有界。

---
