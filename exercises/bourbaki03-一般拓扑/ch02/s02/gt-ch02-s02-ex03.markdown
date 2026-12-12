## 题面

设 $\mathfrak{F}_1, \mathfrak{F}_2$ 是无限集 X 上两个不同的超滤子。证明一致结构 $\mathcal{U}(\mathfrak{F}_1)$ 与 $\mathcal{U}(\mathfrak{F}_2)$（ $\S$ I 习题 I）不可比较，且它们的上确界是离散一致结构。它们的下确界是什么？由此推出 X 上 Hausdorff 一致结构的全体与 $\mathfrak{P}(\mathfrak{P}(X))$ 等势[参看第一章 $\S$ 8 习题 6 a)]。

## 解答

依 §1 习题 1 的前提，这里取两个非主超滤子。因 $\mathfrak F_1\ne\mathfrak F_2$，可选互补的 $A\in\mathfrak F_1,B=X\setminus A\in\mathfrak F_2$。若 $V_C\subseteq V_A$ 且 $C\in\mathfrak F_2$，因 $C$ 至少两元，所有两点对的包含迫使 $C\subseteq A$，则 $A\in\mathfrak F_2$，矛盾。故 $V_A\notin\mathcal U(\mathfrak F_2)$，交换两者同样，得到不可比。又 $V_A\cap V_B=\Delta$，所以最小上界是离散一致结构。

两滤子的交本身是一致结构，其基可取
$$
\Delta\cup(C\times C)\cup(D\times D),\qquad
C\in\mathfrak F_1,\quad D\in\mathfrak F_2,\quad C\cap D=\varnothing .
$$
确实，任一共同邻近集分别含一个 $V_C$ 和 $V_D$，可用 $C\cap A,D\cap B$ 缩成不交。这些基元素各是等价关系，满足一致性公理，且属于两滤子。因而两滤子的交是最大下界。若把记号扩张至主超滤子，主超滤子都给离散一致结构，不可比断言就需上述非主的限制。

记 $|X|=\kappa$。这里构造 $2^{2^\kappa}$ 个不同非主超滤子以给出下界。取与 $X$ 等势的集合
$$
Y=\{(s,H):s\subseteq\kappa\text{ 有限},\ H\subseteq\mathfrak P(s)\},
$$
并对每个 $T\subseteq\kappa$ 定义 $Y_T=\{(s,H):T\cap s\in H\}$。任意有限多个不同 $T$ 的交/补图样都有至少 $\kappa$ 个实现点：先选有限 $s_0$ 使这些 $T\cap s_0$ 两两不同，再令 $s$ 遍取 $s_0$ 的有限扩张，在 $H$ 中按给定图样选择这些不同交集。于是对每个 $T$ 独立选取 $Y_T$ 或其补集，连同余有限滤子满足有限交性质，延拓成一个非主超滤子。不同选法给不同超滤子，所对应的一致结构也不同并且 Hausdorff（§1 习题 1 的离散拓扑）。反向，一致结构由 $\mathfrak P(X\times X)$ 的子集给定，而 $|X\times X|=\kappa$，故至多 $2^{2^\kappa}$ 个。两界相合即得等势。

---
