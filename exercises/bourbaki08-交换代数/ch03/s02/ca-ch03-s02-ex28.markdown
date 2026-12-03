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

---
