## 题面

设 X 为拓扑空间，$\mathcal{F}$ 为 X 上的一个预层。

对 X 的每个开子集 U，以 $\mathrm{S}_{\mathrm{U}}(\mathcal{F})$ 表示满足下列性质的偶 $(\mathcal{V}, (s_{\mathrm{V}})_{\mathrm{V} \in \mathcal{V}})$ 所成的集：

**(i)** $\mathcal{V}$ 的元素是 X 的开子集，且有 U = $\bigcup_{V\in\mathcal{V}}V$ ；

**(ii)** 对每个 $\mathrm{V} \in \mathcal{V}$ ，有 $s_{\mathrm{V}} \in \mathcal{F}(\mathrm{V})$ ；

**(iii)** 对 V 的元素的每对 (V, W)，有 $s_{V} \mid (V \cap W) = s_{W} \mid (V \cap W)$ 。

预层 $\mathcal{F}$ 称为分离的，若对每个元素 $(\mathcal{V},(s_{\mathrm{V}}))$ （属于 $\mathrm{S_U}(\mathcal{F})$ ），至多存在一个元素 $s\in \mathcal{F}(\mathrm{U})$ ，使得 $s\mid \mathrm{V} = s_{\mathrm{V}}$ （对所有 $\mathrm{V}\in \mathcal{V}$ ）。

**a)** 证明层是分离预层。

**b)** 对 X 的每个开集 U，给集合 $\mathrm{S}_{\mathrm{U}}(\mathcal{F})$ 装备最粗的等价关系 R，使得对两个族 $s = (\mathcal{V}, (s_{\mathrm{V}})_{\mathrm{V} \in \mathcal{V}})$ 与 $t = (\mathcal{W}, (t_{\mathrm{W}})_{\mathrm{W} \in \mathcal{W}})$ （均属于 $\mathrm{S}_{\mathrm{U}}(\mathcal{F})$ ），有 $s\,R\,t$ ，其条件是：对每个开集 $V \in \mathcal{V}$ ，存在开集 $W \in \mathcal{W}$ 使得 $W \subset V$ 且 $s_{V}|_{W} = t_{W}$ 。以 $\mathcal{F}^{+}(U)$ 表示等价类所成的集。

设 U 与 V 为 X 的开子集且 $V \subset U$ 。证明存在唯一的映射 $\sigma_{\mathrm{UV}}: \mathcal{F}^{+}(\mathrm{U}) \to \mathcal{F}^{+}(\mathrm{V})$ ，使得某个元素 $(\mathcal{W}, (t_{\mathrm{W}})_{\mathrm{W} \in \mathcal{W}})$ （$\mathrm{S}_{\mathrm{U}}(\mathcal{F})$ 的）的类的象是元素 $(\mathcal{W}_{\mathrm{V}}, (t_{\mathrm{W}}|_{\mathrm{W} \cap \mathrm{V}}))$ 的类，其中以 $\mathcal{W}_{\mathrm{V}}$ 表示诸集 $W \cap V$ （$W \in \mathcal{W}$）所成的族。

**c)** 证明 $(\mathcal{F}^{+}(\mathrm{U}),\sigma_{\mathrm{UV}})$ 是一个分离预层。

$d)$ 证明存在唯一的预层态射 $i_{\mathcal{F}}: \mathcal{F} \to \mathcal{F}^{+}$ ，使得对 X 的每个开集 U 与每个元素 $s \in \mathcal{F}(U)$ ，截面 $i_{\mathcal{F}}(s)$ 是元素 ( $\{U\}, (s_U)_{U \in \{U\}}$ ) （$S_U(\mathcal{F})$ 的）的类。

**e)** 证明对 X 上每个分离预层 $\mathcal{G}$ 与每个预层态射 $f\colon \mathcal{F} \to \mathcal{G}$ ，存在唯一的预层态射 $f^{+}\colon \mathcal{F}^{+} \to \mathcal{G}$ 使得 $f = f^{+} \circ i_{\mathcal{F}}$ 。

**f)** 证明 $i_{\mathcal{F}}$ 是同构当且仅当 $\mathcal{F}$ 是层。

**g)** 若 $\mathcal{F}$ 是分离预层，证明预层 $\mathcal{F}^{+}$ 是层。

**h)** 证明对每个层 $\mathcal{G}$ 与每个预层态射 $f\colon \mathcal{F}\to \mathcal{G}$ ，存在唯一的态射 $f^{++}\colon \mathcal{F}^{++}\to \mathcal{G}$ 使得 $f = f^{++}\circ i_{\mathcal{F}^+}\circ i_{\mathcal{F}}$ 。由此推出层 $\mathcal{F}^{++}$ 同构于 $\mathcal{F}$ 的伴随层。

**i)** 设 A 为基数 $\geqslant2$ 的集合，F 为 X 上由 $\mathcal{F}(\mathrm{U})=\mathrm{A}$ 给出的预层。对 X 的每个开集 U，限制映射都是 A 的恒同映射。证明 F 不是层。对 X 的每个开集 U 计算 $\mathcal{F}^{+}(\mathrm{U})$ 。特别验证：若存在 X 的不连通的开子集，则 $F^{+}$ 不是层。

## 解答

**按题面关系逐字理解。** 以下把“最粗”解释为由所列比较生成的等价关系。若真取包含所有这些比较的最粗等价关系，则它恒为全关系。

**a)** 层的唯一粘合公理正是分离性。

**b–d)** 把两匹配族同时限制到开集时，生成比较中的包含和相等仍成立，故得到唯一限制映射；逐次限制等于直接限制，单元族给出题述自然态射。还能精确描述此构造：当 $U\ne\varnothing$，每个匹配族所有成员限制至空集皆为同一 $a\in\mathcal F(\varnothing)$（用重叠上一致再限到空集）。生成比较保持此 $a$。把带值 $a$ 的空集加入覆盖并不改变等价类，此后任何同值 $a$ 的两族都通过空集这一成员被比较。因此 $\mathcal F^+(U)$ 恰是可由匹配族实现的这些 $a$。空开集上的空覆盖因比较条件无须检验而把所有类合并，故 $\mathcal F^+(\varnothing)$ 为单点。只要 $U$ 非空，任一覆盖有一个非空成员，其限制保留 $a$，遂有分离性。

**e–h)** 题面构造使某些真层中的不同截面被合并。例如在单点空间上取由至少两个元素组成的层，其空集截面唯一。上述 $\mathcal F^+$ 在单点上只有一个截面，故其恒同态射无法按 (e) 或 (h) 的方式因子化，(f) 的“层则为同构”亦失败。另一方面，若 $i_{\mathcal F}$ 按原构造是同构，则 $\mathcal F(\varnothing)$ 单点且 $\mathcal F(U)$ 至多单点；逐字构造的满射性恰给任何匹配族提供全局截面，故 $\mathcal F$ 是层。(g) 也不成立：取圆周的连通二重覆叠的连续截面层。它是层，局部有截面而全圆没有（度数乘法排除全局截面）。上述构造在有原截面的开集上单点，在全圆为空，所以它的局部唯一截面相合却不能粘合。

标准修正是以**共同加细覆盖上的逐项相等**作等价关系，即以在每个点所代表的芽相同为条件，并在 (e) 中要求目标为层。此时分离性来自逐点比较芽；限制及 $i_{\mathcal F}$ 按原公式得到。到层的态射把匹配族送到可唯一粘合的族，因而唯一因子化。若 $\mathcal F$ 已是层，粘合是 $i_{\mathcal F}$ 的逆。若 $\mathcal F$ 分离，$\mathcal F^+$ 中相合的各局部类任选局部代表后，在交集上芽相等，分离性使这些原截面在交集上相等，故构成一个全体上的匹配族；它给出唯一粘合。故一般 $\mathcal F^{++}$ 为层并有 (h) 的普适性质，由之得到标准构造下 (f) 的逆向。只把 (b) 改用共同加细而保留 (e) 的分离目标依然不够：取任一分离而不能粘合的 $\mathcal F$，将其恒同态射因子化将把 $\mathcal F^+$ 中已有的粘合送回 $\mathcal F$，矛盾。

**i)** 原常值预层在空集有至少两个截面，故非层。每个非空开集的相合族因限制到空集仍为恒等，全部取同一 $a\in A$；因此 $\mathcal F^+(U)=A$ 对 $U\ne\varnothing$，而在空集为单点（在上述标准修正下也相同）。一个不连通开集的两片可取不同 $a$，在空交上相合，却无法粘合。

---
