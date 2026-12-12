## 题面

¶ 设 X 是紧空间，用 A 表示赋范代数 C(X; R)。对 A 的每个子集 M，用 V(M) 表示点 $x \in X$ 中使 $u(x) = o$ （对一切 $u \in M$ ）成立者所成之集。对 X 的每个子集 Y，用 $\Im(Y)$ 表示元素 $u \in A$ 中使 $u(x) = o$ （对一切 $x \in Y$ ）成立者所成之集。

a) V(M) 是 X 的闭子空间，而 $\Im(Y)$ 是 A 的闭理想。若 a 是由 A 的子集 M 生成的 A 的理想，则 $\mathrm{V}(\mathrm{M})=\mathrm{V}(\mathfrak{a})$ ；V 与 $\Im$ 是逆序映射（关于包含序关系），并且我们有 $V\{o\}=X$ ；$\mathrm{V}(\mathrm{A})=\varnothing$ ；对 A 的每个单位 u 有 $\mathrm{V}(\{u\})=\varnothing$ ；

$$
\mathrm{V} \left(\bigcup_ {\lambda \in \mathrm{L}} \mathrm{M} _ {\lambda}\right) = \mathrm{V} \left(\sum_ {\lambda \in \mathrm{L}} \mathrm{M} _ {\lambda}\right) = \bigcap_ {\lambda \in \mathrm{L}} \mathrm{V} (\mathrm{M} _ {\lambda})
$$

对 A 的子集的每个族 $(\mathbf{M}_{\lambda})_{\lambda \in \mathbf{L}}$ 成立；$\mathbf{V}(\mathbf{M}. \mathbf{M}') = \mathbf{V}(\mathbf{M}) \cup \mathbf{V}(\mathbf{M}')$ ；$\Im(\mathbf{X}) = \{\mathrm{o}\}$ ；$\Im(\emptyset) = \mathbf{A}$ ；$\Im\left(\bigcup_{\lambda \in \mathbf{L}} \mathbf{Y}_{\lambda}\right) = \bigcap_{\lambda \in \mathbf{L}} \Im(\mathbf{Y}_{\lambda})$ 对 X 的子集的每个族 $(\mathbf{Y}_{\lambda})_{\lambda \in \mathbf{L}}$ 成立。

b) 证明：若 a 是 A 的任一理想，则 $\Im(\mathrm{V}(a)) = \overline{a}$ ；又若 Y 是 X 的任一子集，则 $\mathrm{V}(\Im(\mathrm{Y})) = \overline{\mathrm{Y}}$ 。（对第一个关系式，注意 $\mathrm{V}(\overline{a}) = \mathrm{V}(a)$ ，因而可设 a 是闭的；注意若 x, y 是 $\mathrm{X} - \mathrm{V}(a)$ 的两个不同的点，则存在 $u \in a$ 使 $u(x) \neq u(y)$ ，并利用第 2 号的命题 4。为证第二个关系式，利用乌雷松定理。）

c) 由 b) 推出：$x \to \Im(\{x\})$ 是 X 到 A 的极大理想所成之集上的双射，因而这些极大理想都是闭的。A 的一个理想是闭的，当且仅当它是诸极大理想的一个交。环 A 无根。

d) 证明映射 $e \to \mathrm{V}(\{e\})$ 是 A 的幂等元所成之集到 X 的既开又闭的子集所成之集上的双射。

一个点 $x \in \mathbf{X}$ 是孤立点，当且仅当极大理想 $\Im(\{x\})$ 是主理想。

## 解答

**(a)** 对每个 \(x\)，点评价 \(A\to\mathbf R\) 是连续环同态。故 \(\Im(Y)\) 为其核的交，是闭理想，而 \(V(M)\) 是函数零集的交，为闭集。两种对应反序。一点将每个 \(u\in M\) 送到零当且仅当将生成理想送到零，故 \(V(M)=V(\mathfrak a)\)。零函数处处为零，单位处处非零，且 \(1\in A\)，给出三个基本公式。并族的公式就是“对族中所有函数都为零”；若 \(\sum_\lambda M_\lambda\) 指并族元素的任意有限和（允许省略各项，因而含每个 \(M_\lambda\)），它也有同一公共零集。若把有限族的和理解为强制从每个集合取一项的 Minkowski 和，原公式一般失败，例如 \(M_1=\{1\},M_2=\{-1\}\)。又 \((uv)(x)=0\) 对所有 \(u\in M,v\in M'\) 当且仅当至少一族在 \(x\) 全为零，故 \(V(MM')=V(M)\cup V(M')\)。关于 \(\Im(X),\Im(\varnothing)\) 和并族的等式均由定义。

**(b)** 连续性使 \(V(\mathfrak a)=V(\overline{\mathfrak a})\)，故 \(\overline{\mathfrak a}\subset\Im(V(\mathfrak a))\)。反向，给定 \(f\) 在 \(V(\mathfrak a)\) 为零和 \(\epsilon>0\)，令 \(K=\{|f|\ge\epsilon\}\)。若 \(K=\varnothing\)，零函数已给出逼近。否则在 \(K\) 的每点可找 \(\mathfrak a\) 中一个不为零的函数。取有限个 \(g_1,\ldots,g_m\) 便使 \(h=\sum_i g_i^2\in\mathfrak a\) 在 \(K\) 上严格正，因紧性有正下界。对 \(t>0\)，\(fh/(h+t)\in\mathfrak a\)。其与 \(f\) 的差在 \(X\setminus K\) 的绝对值小于 \(\epsilon\)，而在 \(K\) 上至多为 \(\|f\|t/\min_Kh\)，可令其小于 \(\epsilon\)。故 \(f\in\overline{\mathfrak a}\)。

显然 \(\overline Y\subset V(\Im(Y))\)。若 \(x\notin\overline Y\)，由正规性取在 \(\overline Y\) 为零而在 \(x\) 取 \(1\) 的函数，故 \(x\notin V(\Im(Y))\)。于是两者相等。

**(c)** 任一真理想有公共零点，否则紧性给出有限个元素，其平方和到处大于零，因而理想含单位。故每个极大理想等于某个点评价核，而每个点评价核确为极大，因为商为 \(\mathbf R\)。不同点评价核不同，由点分离。每个核闭，且 (b) 给出闭理想都是这些核的交；反向也成立。所有点评价核的交为零，故 Jacobson 根为零。

**(d)** 幂等函数逐点只取 \(0\) 和 \(1\)，其零集开闭，且由零集唯一确定。反之任何开闭集可作其补集的示性函数，得到相应幂等元。

若 \(x\) 孤立，\(\Im(\{x\})\) 由 \(X\setminus\{x\}\) 的示性函数生成。反之若由 \(f\) 生成，则 \(Z(f)=\{x\}\) 且 \(\sqrt{|f|}\) 属于该理想。写 \(\sqrt{|f|}=hf\)，在 \(y\ne x\) 上有 \(|h(y)|=|f(y)|^{-1/2}\)。若 \(x\) 非孤立，由 \(f(x)=0\) 及连续性这会使 \(h\) 在任意邻域无界，违反 \(h\) 连续且 \(X\) 紧。因此 \(x\) 孤立。

---
