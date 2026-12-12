## 题面

**第 28 题**

设 A 为带线性拓扑的交换环，E、F 为带线性拓扑的两个拓扑 A-模。若 V（分别 W）遍历 E（分别 F）的开子模集合，则子模

$$
\operatorname{Im} (\mathrm{V} \otimes_ {\mathbf {A}} \mathrm{F}) + \operatorname{Im} (\mathrm{E} \otimes_ {\mathbf {A}} \mathrm{W})
$$

在 $\mathbf{E} \otimes_{\mathbf{A}} \mathbf{F}$ 中构成某个 0 的邻域基本系，该 $\mathbf{E} \otimes_{\mathbf{A}} \mathbf{F}$ 的拓扑与其在拓扑环 A 上的模结构相容，称为 E 和 F 上给定拓扑的张量积。此 A-模的 Hausdorff 完备化 $(\mathbf{E} \otimes_{\mathbf{A}} \mathbf{F})^{\wedge}$ 是一个 $\hat{\mathbf{A}}$-模，称为 E 与 F 的完备张量积。

**(a)** 证明若 $(\mathrm{V}_{\lambda})$（分别 $(\mathrm{W}_{\mu})$）是 E（分别 F）中由子模组成的 0 的邻域基本系，则 $(\mathbf{E} \otimes_{\mathbf{A}} \mathbf{F})^{\wedge}$ 典范同构于如下 A-模逆系统的逆极限

$$
\left(\mathrm{E} / \mathrm{V} _ {\lambda}\right) \otimes_ {\mathrm{A}} \left(\mathrm{F} / \mathrm{W} _ {\mu}\right);
$$

推出 $(\mathbf{E} \otimes_{\mathbf{A}} \mathbf{F})^{\wedge}$ 是一个 $\hat{\mathbf{A}}$-模，且典范同构于 $(\hat{\mathbf{E}} \otimes_{\hat{\mathbf{A}}} \hat{\mathbf{F}})$；它也记作 $\hat{\mathbf{E}} \widehat{\otimes}_{\hat{\mathbf{A}}} \hat{\mathbf{F}}$。

**(b)** 设 $\mathbf{E}'$、$\mathbf{F}'$ 为两个带线性拓扑的拓扑 A-模，且 $u: \mathbf{E} \to \mathbf{E}', v: \mathbf{F} \to \mathbf{F}'$ 为两个连续 A-线性映射；证明 $u \otimes v: \mathbf{E} \otimes \mathbf{F} \to \mathbf{E}' \otimes \mathbf{F}'$ 关于 $\mathbf{E} \otimes \mathbf{F}$ 和 $\mathbf{E}' \otimes \mathbf{F}'$ 上的张量积拓扑是连续的；将连续线性映射记为 $u \hat{\otimes} v$，其为 $(\mathbf{E} \otimes \mathbf{F})^{\wedge} \to (\mathbf{E}' \otimes \mathbf{F}')^{\wedge}$ 且对应于 $u \otimes v$。

**(c)** 设 B、C 为带线性拓扑的两个交换 A-代数，使得典范映射 $\mathbf{A} \to \mathbf{B}$、$\mathbf{A} \to \mathbf{C}$ 连续（为简便起见，称 B、C 为拓扑 A-代数）。证明 $(\mathbf{B} \otimes_{\mathbf{A}} \mathbf{C})^{\wedge}$ 具有典范的拓扑 A-代数结构，称为代数 B、C 的完备张量积。定义典范连续表示

$$
\rho \colon \mathbf {B} \rightarrow (\mathbf {B} \otimes_ {\mathbf {A}} \mathbf {C}) ^ {\wedge}, \quad \sigma \colon \mathbf {C} \rightarrow (\mathbf {B} \otimes_ {\mathbf {A}} \mathbf {C}) ^ {\wedge}
$$

具有如下性质：对于每个完备 Hausdorff 交换拓扑 A-代数 D 以及每一对连续 A-同态 $u\colon B\to D$、$v\colon C\to D$，存在唯一的连续 A-同态 $w\colon(B\otimes_{A}C)^{\wedge}\to D$，使得 $u=w\circ\rho$ 且 $v=w\circ\sigma$。

**(d)** 设 m 为 A 的理想，且 A 上的拓扑是 m-进拓扑。若 E 和 F 都赋予 m-进拓扑，证明在 $E \otimes_{A} F$ 上，E 和 F 上拓扑的张量积就是 m-进拓扑。推出 $(\mathbf{E} \otimes_{\mathbf{A}} \mathbf{F})^{\wedge}$ 同构于逆极限 $\varprojlim ((\mathrm{E} / \mathfrak{m}^{n+1}) \otimes_{\mathbf{A}} \mathbf{F})$ 和 $\varprojlim (\mathbf{E} \otimes_{\mathbf{A}} (\mathbf{F} / \mathfrak{m}^{n+1}\mathbf{F}))$。

## 解答

先记 $L(V,W)=\operatorname{Im}(V\otimes F)+\operatorname{Im}(E\otimes W)$。这些子模对取更小的 $V,W$ 有向，故为线性拓扑的基。若 $z=\sum_i e_i\otimes f_i$，对任一 $L(V,W)$ 可选 $A$ 的开理想 $I$，使每个 $Ie_i\subseteq V$，从而 $Iz\subseteq L(V,W)$。结合 $L(V,W)$ 是子模即得标量作用的联合连续性。

**(a)** 张量积右正合给出
$$
(E\otimes_A F)/L(V,W)\simeq (E/V)\otimes_A(F/W).
$$
用第 14 题取逆极限即得所求。每个右边离散模是拓扑 $A$ 模，其每一元素的零化子开，所以标量作用可经离散商延至 $\hat A$（对有限多个元素取零化子之交即可核验作用规则）。逆极限因此有 $\hat A$ 作用。再用 $\hat E/\overline V\simeq E/V$、$\hat F/\overline W\simeq F/W$。在这些离散模上，固定任意两个张量因子时，可将 $\hat A$ 元素以 $A$ 元素逼近到在两个因子上作用相同，所以对 $A$ 的平衡关系已经给出对 $\hat A$ 的平衡关系。因此两个完备张量积具有同样的商逆系统，得到 $\hat E\,\widehat\otimes_{\hat A}\hat F$。

若把题面未标完备符号的一处理解为普通代数张量积，则该等同一般不成立。例如 $A=k$ 离散，$E=F=k^{\mathbb N}$ 为积拓扑，已完备。完备张量积是全部无限系数矩阵（各有限矩形截断相容），而代数张量积的元素是有限个一阶矩阵的和，其有限矩形秩一致有界，所以不包含无限单位矩阵。

**(b)** 取目标开子模 $V',W'$，以连续性选 $V,W$ 使 $u(V)\subseteq V'$、$v(W)\subseteq W'$，便有 $(u\otimes v)(L(V,W))\subseteq L(V',W')$。由 Hausdorff 完备化的泛性质，得到唯一延拓 $u\widehat\otimes v$。

**(c)** 可在 $B,C$ 中以开理想取基，此时 $L(V,W)$ 是环理想，上述逆极限由离散商环组成，故为拓扑 $A$ 代数。令 $\rho(b)$、$\sigma(c)$ 分别为 $b\otimes1$、$1\otimes c$ 的典范像。对 $u,v$，用公式 $b\otimes c\mapsto u(b)v(c)$ 定义代数张量积上的映射。若 $J$ 是目标开理想，选开理想 $V,W$ 使 $u(V),v(W)\subseteq J$，则公式把 $L(V,W)$ 送入 $J$，故连续。完成后唯一延拓，且唯一性亦由这些生成元与代数张量积的稠密性给出。

**(d)** 当 $V=\mathfrak m^iE$、$W=\mathfrak m^jF$，两张量像分别是 $\mathfrak m^i(E\otimes_A F)$ 与 $\mathfrak m^j(E\otimes_A F)$，其和为指数 $\min(i,j)$ 的幂所乘子模。因此正是 $\mathfrak m$-进拓扑。模 $\mathfrak m^{n+1}$ 的商可写为 $(E/\mathfrak m^{n+1}E)\otimes_A F$，也可写为 $E\otimes_A(F/\mathfrak m^{n+1}F)$，取逆极限给出两式。

---
