## 题面

¶ a) 拓扑空间 X 的开子集 U 称为正则的，如果 $\mathbf{U} = \alpha(u)$（§ 1，习题 3）；等价地，U 是正则的开集，如果 U 是某个闭集的内部。如果 X 的正则开子集构成 C 的一个基，则称 X 是半正则的（并称它的拓扑 C 是半正则的）。证明：若 C 满足公理 $(\mathrm{O}_{\mathrm{III}})$，则 C 是半正则的。

b) 证明两个正则开集的交是正则开集。由此推出：关于 $\mathcal{C}$ 的正则开集构成 X 上一个拓扑 $\mathcal{C}^*$ 的基，该拓扑比 $\mathcal{C}$ 粗且半正则；$\mathcal{C}^*$ 称为与 $\mathcal{C}$ 相伴随的半正则拓扑。证明：对 X 的每个在 $\mathcal{C}$ 中开的子集 U，U 关于 $\mathcal{C}^*$ 的闭包与它在 $\mathcal{C}$ 中的闭包相同；且若 X 关于 $\mathcal{C}$ 可达，则 X 关于 $\mathcal{C}^*$ 的孤立点与关于 $\mathcal{C}$ 的孤立点相同。证明 $\mathcal{C}^*$ 是豪斯多夫的当且仅当 $\mathcal{C}$ 是豪斯多夫的[利用§ 1 的习题 3 d)]；最后证明：若 Y 是正则空间，则 X 到 Y 中的连续映射在拓扑 $\mathcal{C}$ 与 $\mathcal{C}^*$ 下是相同的。

c) 设 X 是半正则空间，$C_{0}$ 是它的拓扑。证明 X 上的拓扑 C 满足 $C^{*} = C_{0}$，当且仅当存在 X 的稠密子集（在拓扑 $C_{0}$ 下）所成的一个集 M，使得 M 中诸集的每个有限交属于 M，且拓扑 C 由 M 与在拓扑 $C_{0}$ 下为开的 X 的子集所成之集的并生成。[考虑（拓扑 C 下的）稠密开子集，并注意 C 中的每个开集是一个（拓扑 C 下的）稠密开集与一个（拓扑 $C_{0}$ 下的）开集的交。]由此构造比正则拓扑更细的非正则豪斯多夫拓扑的例子（*甚至比可度量化紧空间的拓扑更细*）。

## 解答

记 $\alpha(U)=\operatorname{int}\overline U$，闭包和内部未加下标时指原拓扑。

**(a)** 给定 $x\in U$ 开，取开 $V$ 使 $x\in V\subset\overline V\subset U$。则 $\alpha(V)$ 由 §1 习题 3 是正则开，且含 $x$ 而包含于 $U$，故为基。

**(b)** 对正则开集 $U,V$，有 $U\cap V\subset\alpha(U\cap V)\subset\alpha(U)\cap\alpha(V)=U\cap V$，故正则开集成基。若 $x$ 不在原开集 $O$ 的闭包，$\alpha(X\setminus\overline O)$ 是含 $x$ 且避开 $O$ 的基本开集（其闭包的内部与 $O$ 不能相交，见 §1 习题 3(d)）。故 $O$ 在两拓扑下闭包相同。原拓扑正则开的 $U$ 在新拓扑下仍是其闭包之内部，因为新拓扑更粗且 $U$ 自己在新拓扑中开。因此新拓扑半正则。若原拓扑为 $T_1$，其开单点也闭，自为正则开，故恰好两者的孤立点相同。若原拓扑 Hausdorff，用 $\alpha$ 分别放大两个不交开邻域仍不交，故新拓扑 Hausdorff；反方向由较细拓扑保持分离性。

设 $f$ 对原拓扑连续、目标正则。给定含 $f(x)$ 的开集 $W$，取开 $V$ 使 $f(x)\in V\subset\overline V\subset W$。则 $x\in\alpha(f^{-1}V)\subset\overline{f^{-1}V}\subset f^{-1}(\overline V)\subset f^{-1}W$，这是新拓扑的邻域。故对新拓扑也连续，反方向由包含关系。

**(c)** 若 $\mathcal C^*=\mathcal C_0$，任一原开集 $U$ 可写为 $\alpha(U)\cap D$，其中 $D=U\cup(X\setminus\overline U)$ 是原拓扑的稠密开集；这些稠密开集有限交仍稠密开，在较粗的 $\mathcal C_0$ 下也稠密。这给所需生成。反过来由题给族生成时，基元为 $V\cap D$，$V$ 在 $\mathcal C_0$ 中开，$D$ 属指定族（可添 $X$）。由于任意两个这样的 $D$ 的交对 $\mathcal C_0$ 稠密，$\mathcal C$ 中 $V\cap D$ 的闭包正是 $\overline V^{\,0}$：测试每个 $W\cap D'$ 是否相交，就等价于 $W$ 是否遇 $V$。更一般，一个开集若为这些基元的并，其闭包为相应 $V$ 的并在 $\mathcal C_0$ 中的闭包。另一方面，对 $\mathcal C_0$ 闭的 $F$，若 $V\cap D\subset F$，由相对稠密性便有 $V\subset F$。故 $F$ 在两拓扑中的内部也相同。于是 $\mathcal C$ 的正则开集恰好是 $\mathcal C_0$ 的正则开集，给 $\mathcal C^*=\mathcal C_0$。

例取 $[0,1]$ 的通常拓扑 $\mathcal C_0$，再添无理点集为开集。该集稠密却非原开集，所以 $\mathcal C$ 严格较细，且仍 Hausdorff。由刚证的判据，其半正则化等于 $\mathcal C_0$；若它正则，则由 (a) 应等于自己的半正则化，矛盾。

---
