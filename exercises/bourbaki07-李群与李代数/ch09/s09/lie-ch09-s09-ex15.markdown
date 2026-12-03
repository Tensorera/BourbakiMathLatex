## 题面

**第 15 题** ¶

设 G 为在拓扑空间 E 上真作用的局部紧拓扑群；设 $\rho$ 是 G 在有限维实向量空间 V 上的一个表示。记 G 上的右 Haar 测度为 dg。

**a)** 设 $\mathcal{P}$ 为 E 的具有如下性质的子集 A 所成的集合：存在 E 的一个开覆盖 $(\mathrm{U}_{\alpha})_{\alpha \in \mathrm{I}}$，使得对于所有 $\alpha \in \mathrm{I}$，$g \in \mathrm{G}$ 中满足 $g\mathrm{A} \cap \mathrm{U}_{\alpha} \neq \emptyset$ 的元素所成的集合在 G 中相对紧。

证明，对于每个支集属于 P 的连续函数 $f: E \to V$，映射 $x \mapsto \int_{G} \rho(g)^{-1} f(gx) dg$ 是从 E 到 V 的连续映射，并且与 G 的作用相容。

**b)** 作如下两种假设之一：

**(i)** 空间 E/G 是正则的；

**(ii)** 存在 E 的一个开子集 U 和 G 的一个紧子集 K，使得 $\mathrm{E} = \mathrm{GU}$，并且 $g\mathrm{U}\cap \mathrm{U} = \varnothing$ 对 $g\notin \mathrm{K}$ 成立。

证明 E 中每一点 x 都有一个属于 P 的邻域（在情形 (i) 中，取 $A = V \cap W$，其中 V 是 x 的一个邻域，当 g 在 G 的某个紧子集之外时满足 $gV \cap V = \varnothing$；W 取为 Gx 的一个在 G 下稳定且包含于 GV 中的闭邻域）。

E 中每一点都有一个在 G 下稳定且满足 (ii) 的开邻域。

**c)** 另外假设 E 是完全正则的。设 $x \in E, v \in V$，使得 x 的固定子群包含于 v 的固定子群。证明存在连续映射 $F : E \to V$，它与 G 的作用相容，且 $\mathrm{F}(x) = v$。（令 F 为 E 上支集属于 P 的连续数值函数空间，并令 $u : F \to V$ 为映射 $\alpha \mapsto \int_{G} \alpha(gx) \rho(g^{-1}). v \, dg$。设 C 是 V 中 v 的一个凸邻域；构造一个属于 P 的 x 的邻域 A，使得 $gx \in A$ 蕴含 $\rho(g^{-1}). v \in C$，并构造 E 上的一个函数 $\alpha$，其支集包含于 A，满足 $\alpha(x) \neq 0$ 且 $\int_{G} \alpha(gx) \, dg = 1$。证明 $u(\alpha)$ 属于 C，并推出 $v \in Im u$。）

## 解答

---
