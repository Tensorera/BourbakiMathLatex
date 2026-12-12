## 题面

设 X 为拓扑空间。

a) 设集 $\mathfrak{P}_{\Omega}(\mathbf{X})$ 赋有诸拓扑 $\mathfrak{C}_{\Omega}, \mathfrak{C}_{\Phi}$（ $\S 2$ ，习题 7）或 $\mathfrak{C}_{\Theta}$（ $\S 8$ ，习题 12）之一。证明：若子集 $\mathfrak{B}$（$\mathfrak{P}_{\Omega}(\mathbf{X})$ 的）是连

通的，且每个 $\mathbf{M} \in \mathfrak{B}$ 都是连通的，则 $\bigcup_{\mathbf{M} \in \mathfrak{M}} \mathbf{M}$ 是连通的。

b) 设 $\mathfrak{S}$ 为 $\mathfrak{P}_{0}(\mathbf{X})$ 的一个子集，它包含 $\mathbf{X}$ 的所有有限非空子集所成之集。证明：若 $\mathbf{X}$ 是连通的，则 $\mathfrak{S}$ 也是连通的[利用 § 2 习题 7 b) 与 § 4 命题 8，并考察诸映射 $(x_{1},\ldots ,x_{n})\to \{x_{1},\ldots ,x_{n}\} ]$。

## 解答

**(a)** 若并集有非平凡分割为相对开集 $U,V$，每个非空连通成员必须整个落在一侧。把 $U,V$ 提升为 $X$ 中开集，两个对应的 $\Box$ 在 $\mathfrak B$ 上给分割，因为所有成员都在并集中；同理用两个 $\Diamond$ 也给这一分割。故在 $\Omega,\Phi$ 或它们的上确界下，均违反 $\mathfrak B$ 连通性。

**(b)** 映射 $X^n\to\mathfrak P_0(X)$ 把元组送到点集，它拉回 $\Box U$ 为 $U^n$，拉回 $\Diamond U$ 为至少一坐标在 $U$ 的开集，故在三种拓扑均连续。各像连通，且对非空 $X$ 共有一个固定单点集，故它们的并（有限非空子集全体）连通。它在最细的 $\Theta$ 拓扑中稠密：若含 $M$ 的基本邻域要求包含于开集 $U$ 且遇有限个开集 $V_i$，从 $M$ 各选一点见证，组成同样在该邻域的有限非空集（若无下条件任取一点）。于是也在含它的 $\mathfrak S$ 中稠密，连通集的相对闭包连通，得结论。$X$ 空时结论同样平凡。

---
