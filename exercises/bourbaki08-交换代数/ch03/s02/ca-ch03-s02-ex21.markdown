## 题面

**第 21 题** ¶

回忆一下，在环 A 上，若一个拓扑是 A-模 $\mathbf{A}_s$ 上的线性拓扑且与 A 的环结构相容，则称其为（左）线性的（第二章，第 2 节，习题 16）。若拓扑环 A 的 $\mathbf{A}_s$ 是线性紧（分别严格线性紧）A-模，则称 A 为（左）线性紧（分别（左）严格线性紧）的。

**(a)** 证明若 A 关于拓扑 T 是左线性紧的，则习题 18 (b) 中定义的拓扑 $T^{*}$ 也与 A 的环结构相容（使用习题 18 (d)）。

**(b)** 假设 $\mathbf{A}$ 是交换的；令 $u \neq 0$ 为 $\mathbf{A} / \Re$ 的幂等元，其中 $\Re$ 是 $\mathbf{A}$ 的 Jacobson 根。证明若 $\mathbf{A}$ 取离散拓扑且为线性紧的，则存在唯一的幂等元 $e \in \mathbf{A}$，其在 $\mathbf{A} / \Re$ 中的像等于 $u$。（在线性仿射簇 $x + \mathfrak{b}$ 中，其中 $\mathfrak{b} \subset \Re$ 且 $x^2 - x \in \mathfrak{b}$，且该簇包含于类 $u$，证明存在最小元 $e + \mathfrak{a}$。使用代数，第 VIII 章，第 6 节，习题 10(a)，推出 $e^2 = e$ 且 $\mathfrak{a} = 0$。考察 $e^2 - e = r$，证明 $r \in \mathrm{Ar}^2$，并证明 $e$ 的唯一性：若 $e_1, e_2$ 是 $\mathbf{A}$ 的两个幂等元且 $e_1 e_2 \in \Re$，则 $e_1 e_2 = 0$。）

**(c)** 证明每个取离散拓扑且线性紧的交换环 A 都是有限个局部环的直积（这些局部环也取离散拓扑且线性紧）。（先考虑 $\Re = 0$ 的情形，使用习题 15 (b) 以及第二章，第 1 节，第 2 节，命题 5；然后将 (b) 应用于 A/ $\Re$ 的幂等元。）

**(d)** 证明每个线性紧（分别严格线性紧）交换环 A 都是线性紧（分别严格线性紧）局部环族的乘积。（令 $(\mathfrak{m}_{\lambda})$ 为 A 的开极大理想族；对于每个开理想 $a$，它不包含 $\mathfrak{m}_{\lambda}$，令 $\mathrm{A}_{\lambda}^{\prime} \times \mathrm{A}_{\lambda}^{\prime \prime}$ 为 A/a 作为两个环的直积分解，使 $\mathrm{A}_{\lambda}^{\prime}$ 是 (c) 中定义的、极大理想为 $(\mathfrak{m}_{\lambda} + \mathfrak{a}) / a$ 的局部环；令 $e_{\lambda}^{\prime}(a)$ 为 $\mathrm{A}_{\lambda}^{\prime}$ 的单位元，并将其视为 A 中模 $a$ 的类；$e_{\lambda}^{\prime}(a)$ 构成一个在 A 中收敛到幂等元 $e_{\lambda}$ 的滤基，且 $Ae_{\lambda}$ 是 A 的闭理想，$e_{\lambda}$ 是其单位元。证明环 $Ae_{\lambda}$ 是局部环，且 A 同构于各个 $Ae_{\lambda}$ 的乘积。）

## 解答

---
