## 题面

设 $\mathrm{E}$ 、$\mathrm{F}$ 与 $\mathrm{G}$ 是三个拓扑向量空间，$\mathfrak{S}$ 是 $\mathrm{E}$ 的有界子集的一个集，$\mathrm{H}$ 是从 $\mathrm{E} \times \mathrm{F}$ 到 $\mathrm{G}$ 中的分别连续双线性映射的一个集。下列性质等价：

$\alpha)$ 对 0 的每个邻域 $\mathbf{W}$ （$\mathbf{G}$ 中）以及每个集 $\mathbf{M} \in \mathfrak{S}$ ，存在 0 的一个邻域 $\mathbf{V}$ （$\mathbf{F}$ 中），使得 $u(\mathbf{M} \times \mathbf{V}) \subset \mathbf{W}$ （对一切 $u \in \mathbf{H}$）。

$\beta)$ 对每个集 $\mathbf{M} \in \mathfrak{S}$ ，$\mathbf{H} \times \mathbf{M}$ 在映射 $(u, x) \mapsto u(x, .)$ 下的像是 $\mathcal{L}(\mathrm{F}; \mathrm{G})$ 的一个等度连续子集。

$\gamma)$ 当 $u$ 取遍 H 时，映射 $y \mapsto u(., y)$ （从 F 到 $\mathcal{L}_{\mathfrak{S}}(\mathrm{E}; \mathrm{G})$ 中）全体所成的集是等度连续的。

这时称 H 是从 $E \times F$ 到 G 中的（分别连续的）双线性映射的一个 S-等度亚连续集。类似地，对 F 的有界子集的一个集 T，我们定义 T-等度亚连续集与 $(\mathfrak{S}, \mathfrak{T})$ -等度亚连续集的概念。

## 解答

固定 $M$，其图像族等度连续的定义正是对每个 $W\ni0$ 有同一个 $V\ni0$ 使 $u(x,V)\subset W$ 对所有 $u\in H,x\in M$ 成立。这给出 $\alpha)\Leftrightarrow\beta)$。

在 $\mathcal L_{\mathfrak S}(E;G)$ 中，给定 $M,W$ 时的一个零邻域约束是 $v(M)\subset W$。线性切片 $y\mapsto u(\cdot,y)$ 将共同的 $V$ 送入这一邻域，当且仅当 $u(M,V)\subset W$。对有限多个约束取 $V$ 的有限交，就得到映射族的等度连续性。从而 $\alpha)\Leftrightarrow\gamma)$，三者等价。交换 $E,F$ 得另一方向的定义，两方向同时成立就是 $(\mathfrak S,\mathfrak T)$ 等度亚连续。

---
