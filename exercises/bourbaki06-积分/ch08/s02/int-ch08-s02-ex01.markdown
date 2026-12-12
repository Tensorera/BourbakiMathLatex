## 题面

设 $(\mathbf{G}_{\iota})_{\iota \in \mathbf{I}}$ 是一族局部紧群，其中除有限个外都是紧的。设 $U_{\iota}$ 是 $\mathbf{G}_{\iota}$ 在一个局部凸空间 $\mathbf{E}_{\iota}$ 中的连续线性表示。对每个 $s = (s_{\iota}) \in \mathbf{G} = \prod_{\iota} \mathbf{G}_{\iota}$ ，设 $U(s)$ 为自同态 $(x_{\iota}) \mapsto (U_{\iota}(s)x_{\iota})$ ，它定义在

$\mathbf{E} = \prod_{\iota}\mathbf{E}_{\iota}$ 上。证明 $U$ 是 $\mathbf{G}$ 在 $\mathbf{E}$ 中的一个连续线性表示。设 $\mathbf{E}'$ 为诸 $E_{\iota}$ 的拓扑直和。设 $V(s)$ 为 $U(s)$ 在 $E'$ 上的限制。证明 V 是 G 在 $E'$ 中的一个连续线性表示。

## 解答

乘积上作用的各坐标 $(s,x)\mapsto U_\iota(s_\iota)x_\iota$ 都连续，故作用连续。直和上的代数表示由有限支集保持不变得到。它的每条轨道局限在有限直和中，故也连续。

取 $G$ 的紧单位邻域 $K=\prod K_\iota$，其中在紧因子上取整个因子。在局部凸直和上，任一连续半范数 $p$ 受 $\sum_\iota p_\iota(x_\iota)$ 控制，其中 $p_\iota$ 为 $p$ 的限制。由紧性与各作用的联合连续性，$q_\iota(v)=\sup_{s\in K_\iota}p_\iota(U_\iota(s)v)$ 连续。因此 $p(V(s)x)\le \sum q_\iota(x_\iota)$ 对 $s\in K$ 一致成立，右边是直和上的连续半范数。这给出单位元附近的等度连续性，与轨道连续性合起来给出联合连续性。

---
