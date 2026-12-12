## 题面

**第 38 题**

设 $G$ 是有限维实李群，$G_0$ 是其单位元连通分支。考虑以下性质：

**(F)** Ad(G) 在 Aut L(G) 中闭。

证明在下列每种情形中 G 都具有性质 (F)：

**(i)** G 连通且幂零；

**(ii)** L(G) 的每个导子都是内导子；

**(iii)** $\mathrm{G}_0$ 具有性质 (F)，且 $\mathrm{G} / \mathrm{G}_0$ 是有限的；

**(iv)** G 是上三角群；

**(v)** $G_{0}$ 是半单的。

## 解答

将 $\operatorname{Aut} L(G)$ 视为 $\operatorname{GL}(L(G))$ 中由保持括号定义的闭李子群，其 Lie 代数为 $\operatorname{Der} L(G)$。

**(i)** 若 $G$ 连通幂零，则 $\operatorname{ad} L(G)$ 由可同时严格上三角化的幂零算子组成。$\operatorname{Ad}(G)=\exp(\operatorname{ad}L(G))$，因为这个集合按幂零 BCH 公式是子群，且由相应指数生成。指数与对数在严格上三角矩阵与幺幂上三角矩阵群之间为互逆多项式，所以此像闭。

**(ii)** 此时 $\operatorname{Ad}:G^\circ\to\operatorname{Aut}L(G)$ 的微分满射，故像含目标单位邻域。于是 $\operatorname{Ad}(G)$ 是开子群，因而也闭。

**(iii)** $L(G)=L(G^\circ)$，而 $\operatorname{Ad}(G)$ 是 $\operatorname{Ad}(G^\circ)$ 的有限个陪集的并，故闭。

**(iv)** 对实可逆上三角矩阵群 $T$，其单位分支 $T^+$ 由正对角元素组成，且 $T/T^+$ 有限。在上三角矩阵 Lie 代数中，严格上三角矩阵按到对角线的距离作旗标，$\operatorname{Ad}(T^+)$ 在各层商上将 $E_{ij}$ 乘正对角比值，而在对角商上为恒等。将各层商用这些坐标直线细分，得到一条全旗标。因此 $\operatorname{Ad}(T^+)$ 本身是一个正对角上三角矩阵群的连通积分子群。后者同胚于实向量空间且可解，故由命题 21 其所有积分子群闭。又正对角上三角群在一般线性群中闭：可逆极限的各个对角元不能为零，故仍为正。应用 (iii)。

**(v)** $L(G)=L(G^\circ)$ 半单，所有导子都为内导子，应用 (ii)。

---
