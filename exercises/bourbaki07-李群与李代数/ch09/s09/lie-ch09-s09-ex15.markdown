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

记 $\mathcal T(A,U)=\{g:gA\cap U\ne\varnothing\}$。固有性蕴含任意 $x,y$ 有邻域 $V_x,V_y$ 使 $\mathcal T(V_x,V_y)$ 相对紧：作用映射 $(g,z)\mapsto (z,gz)$ 的对应纤维紧，取覆盖其 $G$ 坐标的相对紧开集，再以该固有映射的闭性排除其余 $g$。$\mathcal P$ 对取子集、平移和有限并封闭；有限并时将对应的开覆盖取共同加细。

**(a)** 若 $x$ 落在 $\mathcal P$ 的支撑控制开集 $U$ 内，则 $f(gx)\ne0$ 蕴含 $g$ 位于 $\mathcal T(\operatorname{supp}f,U)^{-1}$ 的紧闭包。在这个固定紧集上，被积函数随 $(g,x)$ 联合连续，且在 $x$ 处关于 $g$ 一致连续变化，故
$$
F(x)=\int_G \rho(g)^{-1}f(gx)\,dg
$$
连续。取 $u=gh$，用右 Haar 测度，得 $F(hx)=\rho(h)F(x)$。

**(b)** 若 $E=GU$ 如 (ii)，则 $\mathcal T(U,hU)\subset hK$，故 $U$ 及其各平移属于 $\mathcal P$。任意点总可先由固有性取开邻域 $V$ 使 $\mathcal T(V,V)$ 相对紧，$GV$ 作为不变开子空间便满足 (ii)。在 (i) 下，由商空间正则性取不变闭邻域 $W$，使 $Gx\subset\operatorname{int}W\subset W\subset GV$。令 $A=V\cap W$。对覆盖 $W$ 的开集 $hV$，其传输集包含在 $h\overline{\mathcal T(V,V)}$ 内；对 $E\setminus W$，传输集为空。故 $A\in\mathcal P$ 且为 $x$ 的邻域。

**(c)** 对 $v$ 的任意闭凸邻域 $C$，开集 $L=\{g:\rho(g^{-1})v\in\operatorname{int}C\}$ 包含 $G_x$。对于上述固有作用映射，$(G\setminus L)\times E$ 的像闭且不含 $(x,x)$，所以缩小 $x$ 的邻域可保证 $gx$ 落入其中即有 $g\in L$。将此邻域与 (b) 中的 $\mathcal P$ 邻域相交得到 $A$。完全正则性给出非负连续函数 $\alpha$，其支撑包含在 $A$ 且 $\alpha(x)>0$：先用连续函数分离 $x$ 与邻域的补集，再作正阈值截断。$\int_G\alpha(gx)\,dg$ 有限且正，将 $\alpha$ 除以它。则 $u(\alpha)=\int_G\alpha(gx)\rho(g^{-1})v\,dg\in C$，因为它是对闭凸集 $C$ 中向量的概率平均。$u$ 的定义域是线性空间，所以 $\operatorname{Im}u$ 是有限维向量空间 $V$ 的闭子空间。对任意 $C$ 得到 $v\in\operatorname{Im}u$。取实际满足 $u(\alpha)=v$ 的函数，再对 $f(y)=\alpha(y)v$ 应用 (a)，便有所求 $F$。

---
