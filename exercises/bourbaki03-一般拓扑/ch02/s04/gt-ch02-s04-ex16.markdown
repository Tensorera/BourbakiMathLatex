## 题面

设 X 是连通紧空间，A、B 是 X 的两个不相交的非空闭子集。证明存在 $\mathbb{C}(\mathrm{A} \cup \mathrm{B})$ 的一个连通分支，其闭包与 A 和 B 都相交。（设 U 是 X 的一致结构的一致邻域，使 $\overline{\mathbf{U}}(\mathbf{A}) \cap \overline{\mathbf{U}}(\mathbf{B}) = \varnothing$。首先证明集 $\mathfrak{M}_{\mathrm{U}}$（即 $\overline{\mathbb{C}(\mathrm{U}(\mathbf{A}) \cup \mathrm{U}(\mathbf{B}))}$ 的既与 $\overline{\mathrm{U}(\mathbf{A})}$ 相交又与 $\overline{\mathrm{U}(\overline{\mathrm{B}})}$ 相交的连通分支组成的集）非空，办法是证明：对每个对称一致邻域 W ⊂ U，存在 $x \in \mathrm{U}(\mathbf{A})$ 与 $y \in \mathrm{U}(\mathbf{B})$ 以及一条连接 x 与 y 的 W-链，其除 x 与 y 外的所有点都属于 $\mathbb{C}(\mathrm{U}(\mathbf{A}) \cup \mathrm{U}(\mathbf{B}))$，然后应用习题 15。对每个一致邻域 V ⊂ U，证明每个 K ∈ $\mathfrak{M}_{\mathrm{V}}$ 包含一个集 H ∈ $\mathfrak{M}_{\mathrm{U}}$，并且集 $\mathfrak{M}_{\mathrm{U},\mathrm{V}}$（由诸集 H ∈ $\mathfrak{M}_{\mathrm{U}}$（包含在某个集 K ∈ $\mathfrak{M}_{\mathrm{V}}$ 中的）组成）在 $\mathfrak{F}(\overline{\mathrm{X}})$ 中是闭的；最后推出，当 V 取遍包含在 U 中的一致邻域时，诸集 $\mathfrak{M}_{\mathrm{U},\mathrm{V}}$ 的交非空）。

## 解答

可用极小连通紧集避开多次缩小邻近集的选择。由习题 14 和 Zorn 引理，取 $X$ 中一个同时交 $A,B$ 的极小连通紧集 $K$：对包含序的一条递减链，交既连通紧，又仍交 $A$ 和 $B$（分别在两个紧集上用有限交性质）。令 $A_0=K\cap A$、$B_0=K\cap B$、$G=K\setminus(A_0\cup B_0)$。$G$ 非空，否则 $A_0,B_0$ 分离 $K$。

先说明紧空间中一条分离事实：若两个不交闭集 $L_1,L_2$ 没有分支同时相遇，则可用两个不交开闭集将整个空间分开，使各 $L_i$ 在自己的那块内。确实，紧空间的分支等于拟分支，故对 $x\in L_1$ 与任意 $y\in L_2$，有开闭集含 $x$ 而不含 $y$。先用 $L_2$ 紧性有限相交，得到一个含 $x$ 且避开全体 $L_2$ 的开闭集；再用 $L_1$ 紧性作有限并，即得分离。

若 $G=P\sqcup Q$ 为非平凡分离，令 $K_P=\bar P\cup A_0\cup B_0$、$K_Q=\bar Q\cup A_0\cup B_0$（闭包在 $K$ 中）。二者是覆盖 $K$ 的真闭子集，交正是 $A_0\cup B_0$，因为 $P,Q$ 在 $G$ 中相对闭。由极小性，$K_P$ 或 $K_Q$ 的任一分支都不能同时交 $A_0,B_0$。上述事实可分别把它们分成两组开闭集，一组含全体 $A_0$，另一组含全体 $B_0$。因两处的分法在交集 $A_0\cup B_0$ 上一致，将同组闭集取并就得到 $K$ 的两个不交非空闭集，矛盾。故 $G$ 连通。

$\bar G$ 必交 $A_0$，否则 $A_0$ 与 $\bar G\cup B_0$ 构成 $K$ 的分离；同理也交 $B_0$。$G\subseteq X\setminus(A\cup B)$，所以包含 $G$ 的分支的闭包同时交 $A,B$，正是所求。此极小连通集的论证也和连续统文献中相应的不可约性引理一致。[Grispolakis, Nadler and Tymchatyn, Some Properties of Hyperspaces with Applications to Continua Theory, Lemma 3.3](https://doi.org/10.4153/CJM-1979-021-9)

---
