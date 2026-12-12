## 题面

**第 23 题** ¶

设 A 为带线性拓扑 T 的交换环。

**(a)** 证明 $\mathfrak{a}$ 的如下理想 $\mathbf{A}$：它们关于 $\mathcal{T}$ 是闭的且 $\mathbf{A} / \mathfrak{a}$ 是 Artin 环，构成 $\mathcal{T}^{(c)}$ 上某个线性拓扑 $\mathbf{A}$ 的 0 的邻域基本系，而该拓扑比 $\mathcal{T}$ 粗（使用代数，第 VIII 章，第 2 节，习题 12）；然后 $(\mathcal{T}^{(c)})^{(c)} = \mathcal{T}^{(c)}$。令 $\mathbf{B}$ 为 $\mathbf{A}$ 关于拓扑 $\mathcal{T}^{(c)}$ 的 Hausdorff 完备环；证明 $\mathbf{B}$ 是严格线性紧的；称 $\mathbf{B}$ 为与 $\mathbf{A}$ 相伴的严格线性紧环。

**(b)** 令 $\mathcal{T}_{\omega}(\mathbf{A})$ 为 $\mathbf{A}$ 上的离散拓扑，$\mathcal{T}_c(\mathbf{A})$ 为拓扑 $(\mathcal{T}_{\omega}(\mathbf{A}))^{(c)}$。拓扑 $\mathcal{T}^{(c)}$ 在 $\mathbf{A}$ 上为 Hausdorff 的充要条件是 $\mathcal{T}$ 为 Hausdorff，且对于每个开理想 $\mathfrak{b}$，它是 $\mathbf{A}$ 中关于 $\mathcal{T}$ 开的理想，拓扑 $\mathcal{T}_c(\mathbf{A}/\mathfrak{b})$ 为 Hausdorff。* 若 $\mathbf{A}$ 是高度 1 的非离散赋值的环（第 VI 章），则 $\mathcal{T}_c(\mathbf{A})$ 不是 Hausdorff。*

**(c)** 假设 A 关于 $\mathcal{T}$ 是线性紧的；则 A 关于 $\mathcal{T}^{(c)}$ 是完备的（但一般不是 Hausdorff 的）。$\mathcal{T}^{(c)}$ 为 Hausdorff 的充要条件是 A 上存在一个严格线性紧且比 $\mathcal{T}$ 粗的线性拓扑；此时 $\mathcal{T}^{(c)}$ 是具有这些性质的唯一拓扑。

**(d)** 设 E 为带线性拓扑且严格线性紧的 A-模。证明若 A 取拓扑 $\mathcal{T}_{c}(A)$，则 E 是拓扑环（注意若 F 是 Artin A-模，则对所有 $x \in F$，x 的湮灭子 a 使得 A/a 是 Artin 环）。推出若 B 是 A 关于拓扑 $\mathcal{T}_{c}(A)$ 的 Hausdorff 完备化，则 E 可看作拓扑 B-模；环 B 同构于严格线性紧局部环的乘积

$B_{\lambda}$（习题 21 (d)），证明 E 同构于严格线性紧子模 $E_{\lambda}$ 的乘积，其中 $E_{\lambda}$ 被指标 $B_{\mu}$ 的 $\mu \neq \lambda$ 湮灭，因而可看作拓扑 $B_{\lambda}$-模（若 $e_{\lambda}$ 是 B 的单位元，取 $E = e_{\lambda}.E$）。

## 解答

**(a)** 若 $\mathfrak a$ 关于 $T$ 闭且 $A/\mathfrak a$ Artin，商带 Hausdorff 线性拓扑；第 14 题 (c) 使商离散，故 $\mathfrak a$ 实际 $T$-开。有限交仍合格，因为其商嵌入有限个 Artin 商的积。以这些理想为邻域基定义较粗的线性环拓扑 $T^{(c)}$。它的基理想都开闭，而任一 $T^{(c)}$-闭理想也 $T$-闭，故再施一次操作给出同一拓扑。其 Hausdorff 完备化为相应离散 Artin 商的逆极限（第 14 题），故由第 19 题严格线性紧。

**(b)** 所给条件充分：若 $0\ne x$，先取 $T$-开理想 $\mathfrak b$ 排除 $x$，再从 Hausdorff 的 $T_c(A/\mathfrak b)$ 取排除其剩余类的 Artin 商理想，拉回即为 $T^{(c)}$ 的所需基理想。一般非必要。取 $T$ 离散，$A$ 为域 $k$ 上适当多变量的多项式环。$T_c(A)$ Hausdorff，因为对任一非零多项式可保留其有限个变量、令其余变量为零，再除以次数足够高的幂得到仍不杀死它的有限维商。但 $A$ 可满射到 $k$ 上任一非离散秩一赋值环 $R$（例如 $R=\bigcup_n k[t^{1/n!}]_{(t^{1/n!})}$，取变量按生成元编号），其核是 $T$-开理想。这样的 $R$ 有非零极大理想 $\mathfrak m$，且 $\mathfrak m^2=\mathfrak m$，因为任一正值都可分为两个正值。任一非零 Artin 商为局部，极大理想幂零，又由 $\mathfrak m^2=\mathfrak m$ 幂等，故极大理想为零，商只能是 $R/\mathfrak m$。所以 $T_c(R)$ 非 Hausdorff，既证明最后一问，也给出反例。正确的必要条件需要求原来的每个开理想在 $T^{(c)}$ 下仍闭，这时该理想可写作各 $\mathfrak b+\mathfrak a$ 的交，其中 $\mathfrak a$ 取 $T^{(c)}$ 的 Artin 商基理想，结论可传到商。

**(c)** 第 16 题 (a) 保证线性紧 $T$ 的任何较粗线性拓扑完备，故 $T^{(c)}$ 完备。若它分离，则由 (a) 的 Artin 商基严格线性紧。反之，若 $S$ 为较粗的严格线性紧拓扑，其 Artin 商邻域在 $T$ 中闭，故 $S$ 比 $T^{(c)}$ 粗，后者因而分离。为见唯一性，对 $T^{(c)}$ 的任一基理想 $\mathfrak a$，第 16 题 (d) 给出 $\bigcap_U(\mathfrak a+U)=\mathfrak a$，其中 $U$ 遍历 $S$ 的开理想；$\mathfrak a,U$ 均 $T$-闭，且 $U$ 的交是零。其在 Artin 模 $A/\mathfrak a$ 中的有向族的交由某一项达到，故某 $U\subseteq\mathfrak a$，说明 $\mathfrak a$ 在 $S$ 中开。两拓扑相同。

**(d)** 这里“拓扑环”应读作“拓扑模”。对 $E$ 的任一开子模 $U$，$E/U$ Artin，其中 $x+U$ 的循环子模同构于 $A/\operatorname{Ann}(x+U)$，故此零化子为 $T_c(A)$-开理想。于是每个轨道标量映射 $a\mapsto ax$ 连续；而 $U$ 是 $A$-子模，这同样给出作用的联合连续性。对离散商 $E/U$，每个元素的作用通过某一 $A/\operatorname{Ann}(x+U)$，故自然延拓给完备环 $B$，计算有限个关系时可在这些零化子的共同交模掉后验证。再由 $E=\varprojlim_U E/U$ 获得连续的 $B$-模结构。

由第 21 题将 $B$ 写为 $\prod_\lambda B_\lambda$，$e_\lambda$ 为坐标单位元。对于每个离散商及其中的任一 $x$，连续映射 $b\mapsto bx$ 在有限个坐标以外的尾积上为零，故 $x$ 只在有限多个 $e_\lambda$ 分量上有非零像。于是该离散商是这些分量的代数直和，Artin 性使非零分量总共只有有限个。因而所有离散商中的有限分解相容给出
$$
E\simeq\prod_\lambda e_\lambda E .
$$
具体地，逆映射在每个 $E/U$ 只取有限个分量的和，故连续，正向由各坐标乘法连续。每个 $e_\lambda E$ 是闭子模，由第 19 题严格线性紧，且被所有其他环因子湮灭。

---
