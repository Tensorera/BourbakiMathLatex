## 题面

**a)** 在 $\mathbf{R}^n$ 中，设 $a_i (1 \leqslant i \leqslant n + 1)$ 是 $n + 1$ 个仿射无关的点。把诸 $a_i$ 的凸包记作 $\mathbf{S}$，把诸 $a_i$（$i \neq k$ 的）的凸包记作 $\mathrm{F}_k$（$1 \leqslant k \leqslant n + 1$）。对每个 $k$，设 $\mathrm{C}_k$ 是包含 $\mathrm{F}_k$ 的紧凸集，并假设

S 含于诸 $C_k$ 之并；证明此时 $\bigcap_{k=1}^{n+1} C_k \neq \emptyset$。（用归谬法并

对 $n$ 作归纳来论证，考察交集 $\mathbf{C}_{n+1}'$（诸 $\mathbf{C}_i$（指标 $i \leqslant n$）的），并设 $\mathbf{C}_{n+1} \cap \mathbf{C}_{n+1}' = \emptyset$，这将允许用一个超平面把这两个凸集严格分离。）

**b)** 设 X 是 Hausdorff 拓扑向量空间 E 中的紧凸集，$(\mathrm{C}_{\lambda})_{\lambda\in\mathrm{L}}$ 是含于 X 中的紧凸集的一个族，使得：对每个具有 n（相应地 m）个元素的集 H ⊂ L，诸 $C_{\lambda}$（指标 $\lambda\in H$）的交（相应地并）非空（相应地等于 X）。证明：若 $m\leqslant n+1$，则交 $\bigcap_{\lambda\in L}C_{\lambda}$ 非空。（这实际上

就是证明：对 L 的任何由 $p \geqslant m$ 个指标组成的有限集 H，我们有 $\bigcap_{\lambda \in H} C_{\lambda} \neq \varnothing$。对

$p$ 作归纳论证，假设结果已对 $p - 1$ 个指标证明。然后再用反证法论证，对每个指标 $i \in \mathbf{H}$ 考察一点 $a_i \in \bigcap_{\lambda \in \mathbf{H} - \{i\}} \mathrm{C}_\lambda$，并借助

Helly 定理（II, 第 68 页, 习题 21）证明诸 $a_{i}$ 生成一个维数为 $p - 1$ 的线性流形，最后应用 $a$。）

## 解答

**a)** 对 $n$ 归纳，零维直接。置 $C'=\bigcap_{i\le n}C_i$，它含 $a_{n+1}$，因而是非空紧凸集。若它与 $C_{n+1}$ 不交，用超平面 $P$ 严格分离两者。因 $F_{n+1}\subset C_{n+1}$、顶点 $a_{n+1}$ 在另一边，$S\cap P$ 是 $(n-1)$ 维单形，由 $P$ 与各边 $[a_{n+1},a_i]$ 的交点生成。其对应第 $i$ 个顶点的对面正是 $F_i\cap P$，含于 $C_i\cap P$。又 $P$ 不遇 $C_{n+1}$，所以 $S\cap P$ 被前 $n$ 个集合的截面覆盖。归纳得 $P$ 遇到 $\bigcap_{i\le n} C_i=C'$，矛盾。

**b)** 按题意取族有足够指标供 $n$ 个、$m$ 个的选择（或把交条件解释为任至多 $n$ 个）。若全交空，由紧性存在一个交空的最小有限子族，记指标为 $1,\dots,p$；有 $p\ge n+1\ge m$。取 $a_i$ 在除 $C_i$ 外所有该子族集合的交中。若这些点仿射相依，把一项非零仿射关系按正负号分开归一，得一共同点，它可由两个不交的指标组分别凸组合而成。因此对于每个 $i$ 至少一种表示避开 $a_i$，令该点属于每个 $C_i$，矛盾。故 $a_i$ 仿射无关。其单形在 $X$ 中，第 $i$ 个对面在 $C_i$ 中；又任取 $m$ 个集合已覆盖 $X$，故该单形被这一子族覆盖。对单形及 $C_i$ 的截集用 a)，得全交非空，仍矛盾。

---
