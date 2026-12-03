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

---
