## 题面

对每个实数 $\alpha > 0$，设 $G_{\alpha}$ 是拓扑群 $\mathbf{R} / \alpha \mathbf{Z}$，并设 $G$ 是拓扑乘积群 $\prod_{\alpha} G_{\alpha}$（$\alpha$ 取遍数 $>0$ 组成的集合）。对每个 $x \in \mathbf{R}$，

设 $t_{\alpha}(x)$ 是 $x$ 在 $G_{\alpha}$ 中的典范像；映射 $\phi : x \to (t_{\alpha}(x))$ 是 $\mathbf{R}$ 到 $G$ 中的一个连续单射同态。我们在 $\mathbf{R}$ 上考虑由 $\phi$ 取的 $G$ 的拓扑的原像拓扑，并用 $E$ 表示由赋以此拓扑的 $\mathbf{R}$ 所成的拓扑群。证明：当把 $E$ 看作 $\mathbf{R}$ 上的向量空间时，其拓扑满足 $(\mathrm{EVT}_{I}^{\prime})$ 与 $(\mathrm{EVT}_{II}^{\prime})$ 但不满足 $(\mathrm{EVT}_{III}^{\prime})$。

## 解答

群同态 $\phi$ 连续，各坐标的核是 $\alpha\mathbf Z$，取交只余 $0$。所得拓扑是由各映射 $t_\alpha$ 生成，通常拓扑到它的恒等映射连续，故满足 $(\mathrm{EVT}'_{\mathrm I})$。对 $\lambda\ne0$，倍乘后的坐标 $t_\alpha(\lambda x)$ 等于 $t_{\alpha/|\lambda|}(x)$ 经自然倍乘同构后的值，因而 $(\mathrm{EVT}'_{\mathrm{II}})$ 也成立。

每个新的零邻域都包含任意大的实数。事实上，只需考虑有限个坐标的限制。在相应的紧有限积中，从 $\phi(n)$ 取一个收敛子列，从其充分靠后的点取差，能得任意大整数且其有限坐标落在所给邻域内。取一个新拓扑的零邻域 $V$ 不含 $1$。对任意通常标量邻域 $U$ 及任意新的向量邻域 $W$，可选绝对值足够大的 $x\in W$，使 $1/x\in U$ 而 $(1/x)x\notin V$。故原点不联合连续。

---
