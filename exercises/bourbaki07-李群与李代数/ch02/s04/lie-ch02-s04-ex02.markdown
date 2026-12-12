## 题面

**第 2 题**

在下列习题中，字母 G 表示一个群。

设 $(\mathbf{G}_{\alpha})$ 是群 $\mathbf{G}$ 上的实滤过，$v$ 是相应的阶函数。令 $\mathbf{H}$ 是 $\mathbf{G}$ 的一个子群。

**(a)** 令 $H_{\alpha} = H \cap G_{\alpha}$。证明 $(\mathrm{H}_{\alpha})$ 是 H 上的实滤过，且相应的阶函数是 v 在 H 上的限制。$H_{\alpha}^{+} = H \cap G_{\alpha}^{+}$，并且 $\mathrm{gr}(\mathrm{H})$ 可与 $\mathrm{gr}(\mathrm{G})$ 的一个分次子群相识别。

**(b)** 假设 H 是正规子群，且 $v(G) \cap \mathbf{R}$ 是 R 的离散子集。记 $(G/H)_{\alpha} = (G_{\alpha}H)/H$。证明 $((G/H)_{\alpha})$ 是 G/H 上的实滤过，且相应的阶函数 $v_{G/H}$ 由下式给出

$$
v _ {\mathrm{G/H}} (x) = \operatorname * {S u p} _ {y \in x} v (y).
$$

证明对所有 $\alpha \in \mathbf{R}$，存在正合列

$$
0 \rightarrow \mathrm{gr} _ {\alpha} (\mathrm{H}) \rightarrow \mathrm{gr} _ {\alpha} (\mathrm{G}) \rightarrow \mathrm{gr} _ {\alpha} (\mathrm{G} / \mathrm{H}) \rightarrow 0.
$$

**(c)** 在 $(b)$ 的假设下，假设 $(G_{\alpha})$ 是中心滤过。证明由 $(G_{\alpha})$ 在 H 和 G/H 上诱导的滤过也都是中心滤过，并且李代数 $\mathrm{gr}(\mathrm{G}/\mathrm{H})$ 可与 $\mathrm{gr}(\mathrm{G})$ 对理想 $\mathrm{gr}(\mathrm{H})$ 取商所得的代数相识别。

## 解答

**(a)** 与 $H$ 取交保持实滤过的等式 $G_\alpha=\bigcap_{\beta<\alpha}G_\beta$。一个 $h\in H$ 所在的滤子指标与它在 $G$ 中完全相同，故阶函数限制不变，$H_\alpha^+=H\cap G_\alpha^+$。因此由包含映射诱导的 $H_\alpha/H_\alpha^+\to G_\alpha/G_\alpha^+$ 为单射。在各分次商群有定义时（例如滤过中心或群交换）得到所述分次子群。若对任意非交换实滤过并未要求 $G_\alpha^+\lhd G_\alpha$，这里一般只能作陪集之单射，不能无条件称作商群。

**(b)** 所需的离散性是 $v(G)\cap\mathbb R$ 在 $\mathbb R$ 无有限聚点。这样，若陪集 $x$ 内阶的上确界有限且为实数，它必由某个代表元取得；若为 $+\infty$，则对任一有限下界均有合适代表元。由此
$$
x\in(G_\alpha H)/H\quad\Longleftrightarrow\quad
\sup_{y\in x}v(y)\ge\alpha .
$$
右端立即给出实滤过的交条件和所写的阶函数。若「离散子集」仅指各点孤立，则这一点不足。例如取交换群 $G=\bigoplus_{j\ge1}\mathbb F_2 e_j$，非零向量的阶为其支撑上 $1-1/j$ 的最小值，$H$ 为各坐标和为零的子群。非零陪集阶的上确界为 $1$，却没有阶至少为 $1$ 的代表元；因此商的指定滤过不满足交条件。

在可取商群的条件下，分次映射满射，因为 $(G/H)_\alpha$ 的每个元素已有 $G_\alpha$ 中的代表。若 $g\in G_\alpha$ 映到 $(G/H)_\alpha^+$，其陪集另有代表 $g'\in G_\beta$、$\beta>\alpha$。则 $g'^{-1}g\in H_\alpha$ 且和 $g$ 在 $\operatorname{gr}_\alpha(G)$ 同类。反向 $H_\alpha$ 的像显然在核中，故得所列正合列。

**(c)** 子群和商群的滤过继承正阶条件及交换子估计，故都中心。对于商，取给定滤子中的代表计算交换子即可。正合列与分次括号相容，而正规性给出 $(G_\alpha,H_\beta)\subset H_{\alpha+\beta}$，故 $\operatorname{gr}(H)$ 是理想，商即为 $\operatorname{gr}(G/H)$。

---
