## 题面

**第 10 题**

设 G 是一个群，B 是 G 的 Tits 子群。沿用习题 3 的记号。对 $s \in S$，以 $G^{(s)}$ 表示子群 $G_{S - \{s\}}$（习题 3 g)）。令 I 为形如 $gG^{(s)}$（其中 $g \in G$、$s \in S$）的 G 的子集的集合，令 C 为形如 $C_g = \{gG^{(s)} \mid s \in S\}$（其中 $g \in G$）的 I 的子集的集合。称 $C_g$ 为 I 的室（§ 1，习题 15）。令 G 通过左平移作用于 I。

**a)** 令 $\mathfrak{F}$ 为 I 的面的集合（即室的子集，参见 §1，习题 15）。令 $F \in \mathfrak{F}$。证明存在 S 的唯一子集 X 和 $g \in G$，使得 $gG_{X} = \bigcap_{a \in F} a$；称 F 为 X 型。证明此时 F 正是 $gG^{(s)}$（其中 $s \in S - X$）的集合，并且它在包含它的任一室中的余维为 $\operatorname{Card}(X)$。证明映射 $j: F \mapsto \bigcap_{a \in F} a$ 是从 $\mathfrak{F}$ 到形如 $gG_{X}$（其中 $g \in G$、$X \subset S$）的 G 的子集的严格递减双射，并与左平移相容。证明：若 $X \subset Y \subset S$，则每个 X 型面都包含唯一的 Y 型面。

**b)** 证明 G 在室集 C 上传递地作用，并且室 $C_{g}$（$g \in G$）的稳定子群等于 $gBg^{-1}$；因此映射 $g \mapsto C_{g}$ 定义了从 G/B 到 C 的双射。

**c)** 证明两个室 $C_{g}$ 和 $C_{g'}$（$g, g' \in G$）相邻（§1，习题 15），当且仅当存在 $s \in S$ 使得 $g' \in g(B \cup BsB)$。

$d)$ 令 $C_1, \ldots, C_n$ 为 I 的室，并置 $C_0 = C_e$。证明以下条件等价：

**(i)** 序列 $\Gamma = (\mathrm{C}_0, \mathrm{C}_1, \ldots, \mathrm{C}_n)$ 是一个单射廊；

**(ii)** 存在由 S 的元素组成的序列 $\mathbf{s} = (s_1, \ldots, s_n)$ 和由 B 的元素组成的序列 $(b_1, \ldots, b_n)$，使得 $C_j = b_1 \bar{s}_1 b_2 \bar{s}_2 \ldots b_j \bar{s}_j (C_0)$（其中 $\bar{s}_j$ 表示双陪集 $Bs_jB$ 的一个给定元素）对 $1 \leqslant j \leqslant n$ 成立。

证明：若这些条件满足，则序列 s 是唯一的：称其为 $\Gamma$ 的类型，记为 $\mathbf{s}(\Gamma)$。证明单射廊是最短的，当且仅当其类型是一个约化分解。证明以下条件得到满足：

(WI 1) 对 I 的任意两个室 C 和 $\mathbf{C}'$，存在唯一的 W 的元素 $t(\mathbf{C},\mathbf{C}')$，使得端点为 C 和 $\mathbf{C}'$ 的最短廊的类型集正是 $t(\mathbf{C},\mathbf{C}')$ 的约化分解集。

(WI 2) 对任意室 C，映射 $\mathrm{C}' \mapsto t(\mathrm{C}, \mathrm{C}')$ 从 I 的室集到 W 是满射。

**e)** 证明两个类型相同且端点相同的最短廊相同。（归结为证明：若 $(s_{1},\ldots,s_{n})$ 是一个约化分解，且 $b_{1},\ldots,b_{n},b_{1}^{\prime},\ldots,b_{n}^{\prime}$ 是 B 的元素，满足 $b_{1}\bar{s}_{1}\ldots b_{n}\bar{s}_{n}\in b_{1}^{\prime}\bar{s}_{1}\ldots b_{n}^{\prime}\bar{s}_{n}B$，则 $b_{1}\bar{s}_{1}\in b_{1}^{\prime}\bar{s}_{1}B$。为此，注意若 $\bar{s}_{1}^{-1}b_{1}^{-1}b_{1}^{\prime}\bar{s}_{1}\notin B$，则此元素将属于 $Bs_{1}B$，于是有 $b_{2}\bar{s}_{2}\ldots b_{n}\bar{s}_{n}\in b\bar{s}_{1}b^{\prime}b_{2}^{\prime}\bar{s}_{2}\ldots b_{n}^{\prime}\bar{s}_{n}B$，其中 $b,b^{\prime}\in B$，这与第 4 项定理 2 的推论 1 矛盾。）

**f)** 证明 I 配备 C 后是一个建筑，称为与 (G, B) 相关的建筑。证明 I 存在唯一的编号（§ 1，习题 20），使得一个面的类型就是 a) 中定义的类型。

**g)** 证明 I 是宽敞的，即 I 的每个面板至少包含于三个室中（参见 § 1，习题 24）。证明以下条件得到满足：

**(G)** 给定一个面板 F、一个室 C、一个廊 $\Gamma = (\mathrm{C}_0, \ldots, \mathrm{C}_n)$，满足 $\mathrm{F} \subset \mathrm{C}_n$ 且长度最短，以及包含 F 的室 $\mathrm{C}'$ 和 $\mathrm{C}''$，它们都异于 $\mathrm{C}_n$，存在元素 $g \in \mathrm{G}$，使得 $g(\mathrm{C}_i) = \mathrm{C}_i$ 对 $0 \leqslant i \leqslant n$ 成立，且 $g(\mathrm{C}') = \mathrm{C}''$。

(归结为 $C_{0} = C$ 的情形；令 $u \in S$ 使 F 为 $S - \{u\}$ 型，并令 s 为 $\Gamma$ 的类型。证明 $(\mathbf{s}, u)$ 是一个约化分解。取 $h \in G$ 使得 $C_{n} = h(\mathrm{C})$；存在 $b'$ 和 $b'' \in B$，使得 $C' = hb'u(\mathrm{C})$ 且 $C'' = hb''u(\mathrm{C})$。然后使用推广到 Tits 子群情形的第 4 项定理 2 的推论 1（参见习题 3 f)），证明存在 $b \in B$ 使得 $bhb'uB = hb''uB$；于是 $b \in hBuBu^{-1}Bh^{-1} \subset (hBh^{-1}) \cup (hBuBh^{-1})$。若 $b \in hBuBh^{-1}$，则有 BhB $\subset BhBuB = BhuB$（同上引），这是不可能的。因此 $b(C_{n}) = C_{n}$，由 e) 得对所有 i 都有 $b(C_{i}) = C_{i}$。）

## 解答

记 $B$ 的双陪集为 $C(w)$，基室为 $\mathcal C_e$，其他室记作 $\mathcal C_g$。

**a)** 习题 3 给任意标准子群的交对应指标交，因此 $\bigcap_{s\notin X}G^{(s)}=G_X$。对同一室 $\mathcal C_g$ 的面，只需取 $X$ 为未出现的标签，立得公式和余维。反向由陪集确定其子群与指标 $X$，再恢复 $\{gG^{(s)}:s\notin X\}$，说明 $j$ 为反序等变双射。若增大缺失标签集为 $Y$，则从此面删去相应顶点，所得子面唯一。

**b)、c)** 左平移传递。各顶点类型不能置换（相等陪集的底子群相同），所以室稳定子是在该室所有顶点稳定子的交，即 $g(\bigcap_sG^{(s)})g^{-1}=gBg^{-1}$。不同室共享缺 $s$ 的面板，等价于 $g^{-1}g'\in\bigcap_{r\ne s}G^{(r)}=G_{\{s\}}=B\cup C(s)$。相等室也符合题意的邻接约定，只要 $S\ne\varnothing$；秩零时唯一室为空室，没有面板。

**d)** 每个非平凡邻接步给唯一 $s_j$，其相对元素在 $B\bar s_jB$。逐步吸收右边的 $B$ 因子，即可选 $b_j$ 使题给公式成立，反向也直接由 c)。若字约化，乘积恰落在相应 $C(w)$，且任何更短廊的端点标签长度至多其步数，故原廊最短。若字非约化，其相应乘积只含子词标签，任一真子词最多 $n-1$，整词的长度也小于 $n$。因此端点标签长度小于 $n$，可选择其任何约化词，由精确乘积分解端点元素而获得更短廊。定义 $t(\mathcal C_g,\mathcal C_{g'})$ 为 $g^{-1}g'$ 的双陪集标签，它和代表选取无关。刚才的两向论证给出 (WI 1)，每个双陪集非空给 (WI 2)。

**e)** 平移起室到基室，设两廊的共同约化类型为 $(s_1,\ldots,s_n)$。第一步代表之差 $a=(b'_1\bar s_1)^{-1}b_1\bar s_1\in C(s_1)^2=B\cup C(s_1)$。若不在 $B$，端点相等意味着一个尾部元素同时属于 $C(s_2\cdots s_n)$ 和 $C(s_1)C(s_2\cdots s_n)=C(s_1\cdots s_n)$，矛盾。因此第一室相同。以它为起室对尾部归纳，整廊相同。

**f)** 每点在某室，d) 与双陪集分解保证连通，故为建筑。编号 $gG^{(s)}\mapsto s$ 唯一，与 a) 的缺失标签约定互补：若 $F$ 在 a) 叫 $X$ 型，则其编号集为 $S\setminus X$。原文把两套类型直接等同会有这一个互补差别。

**g)** 每面板上的室由 $G_{\{u\}}/B$ 参数化，(2) 给至少三室。证明 (G) 时可假定起室为基室。若 $\mathcal C_n=h\mathcal C_e$ 且末面板缺标签 $u$，令 $w$ 为原廊约化类型的乘积。必须有 $\ell(wu)=\ell(w)+1$，否则相邻室 $h\bar u\mathcal C_e$ 仍含末面板且距基室少一步。这也说明题提示中的面板在 a) 的陪集类型应为 $\{u\}$。含该面板的另两个室均可写为 $hb'\bar u\mathcal C_e,hb''\bar u\mathcal C_e$。二者的代表都在 $C(wu)$，故有 $b\in B$ 将前者送到后者。由这条等式，$h^{-1}bh\in B\bar uB\bar u^{-1}B=B\cup C(u)$。若在 $C(u)$，则 $bh\in C(w)C(u)=C(wu)$，而 $b\in B$ 又给 $bh\in C(w)$，矛盾。故 $b$ 还固定 $\mathcal C_n$，并固定起室。$b$ 保邻接类型，由 e) 的最短廊唯一性它固定全廊各室，满足 (G)。

---
