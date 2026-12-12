## 题面

设 $G, H$ 是两个 Fréchet 空间，$G_0$（相应地 $H_0$）是 $G$（相应地 $H$）的稠密子集，$t \mapsto \Phi_t$ 是 $T$ 到空间 $F = \mathcal{B}(G, H)$（即 $G \times H$ 上连续双线性型组成的空间，赋以逐点收敛拓扑）中的映射。假设：$1^\circ$ 对每个对 $(a, b) \in G_0 \times H_0$，$t \mapsto \Phi_t(a, b)$ 都是本质 $\mu$-可积的；$2^\circ$ 若对每对有界子集 $A \subset G$、$B \subset H$，令 $q_{A,B}(\Phi) = \sup_{(x, y) \in A \times B} |\Phi(x, y)|$，其中

对每个 $\Phi \in \mathcal{B}(\mathrm{G},\mathrm{H})$ 都有 $\int^{*}q_{\mathrm{A},\mathrm{B}}(\Phi_t)d\mu (t) < + \infty$。在这些条件下，试证 $t\mapsto \Phi_t$ 是标量本质 $\mu$-可积的，且 $\int \Phi_t d\mu (t)\in \mathrm{F}$（利用 Lebesgue 定理，归结为应用定理 1 的推论 1）。$\mathrm{H} = \mathbf{R}$ 的特殊情形。

## 解答

对 $x\in G,y\in H$ 取 $a_n\in G_0,b_n\in H_0$ 收敛于它们，令 $A=\{x,a_1,a_2,\ldots\}$、$B=\{y,b_1,b_2,\ldots\}$。两集合有界，故 $|\Phi_t(a_n,b_n)|$ 受同一可积上控制，且逐点趋于 $\Phi_t(x,y)$。由假设和支配收敛，此极限本质可积。逐点拓扑的标量测试由这些坐标的有限和给出，故 $\Phi$ 标量本质可积。

定理 1 推论 1 分别应用在 $G,H$ 的对偶上，表明 $L(x,y)=\int\Phi_t(x,y)d\mu(t)$ 分别连续。取 $H$ 的可数零邻域基 $(V_n)$。闭集 $\{x:|L(x,y)|\le1\ \forall y\in V_n\}$ 覆盖 $G$；Baire 定理给出其中一个有内点。取该闭集的差集便得 $L$ 在两个零邻域的积上有界，故联合连续。当 $H=\mathbf R$ 时，以 $L(x,1)$ 识别双线性型，结论即逐点定义于稠密集的线性型族在这些上控制下有连续线性积分。

---
