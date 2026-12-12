## 题面

设 $E_{0}=Q_{p}^{N}$ 是 p 进域 $Q_{p}$（GT, III, § 6, 习题 23）上的向量空间，它是由每个都恒等于 $Q_{p}$ 的因子所组成的可数无穷乘积。设 $P\subset E_{0}$ 是集合 $Z_{p}^{N}$，并设 E 是由 P 生成的 $E_{0}$ 的向量子空间。在加群 P 上我们考虑诸因子 $Z_{p}$ 的拓扑的乘积紧拓扑，并用 B 表示 P 关于此拓扑的 0 的邻域滤子。证明：B 是 E 上某个与 E 的加群结构相容的拓扑 T 的 0 的基本邻域系，该拓扑满足 $(\mathrm{EVT}_{\mathrm{I}}^{\prime})$ 与 $(\mathrm{EVT}_{\mathrm{III}}^{\prime})$ 但不满足 $(\mathrm{EVT}_{\mathrm{II}}^{\prime})$（证明位似 $x\mapsto x/p$ 在 E 中不连续）。

## 解答

$E=\bigcup_{m\ge0}p^{-m}P$。令 $P$ 为开子群，在每个陪集上平移 $P$ 的积拓扑，就得到题给加法群拓扑。若 $x\in p^{-m}P$，当 $\lambda\in p^m\mathbf Z_p$ 时 $\lambda x\in P$，并且 $\lambda\to0$ 时在每个坐标趋零，故满足 $(\mathrm{EVT}'_{\mathrm I})$。$P$ 的基本邻域只对有限个坐标施加条件 $x_j\in p^{n_j}\mathbf Z_p$，因此对 $\lambda\in\mathbf Z_p$ 稳定。这给出原点的联合连续性 $(\mathrm{EVT}'_{\mathrm{III}})$。但 $x/p\in P$ 要求所有坐标均在 $p\mathbf Z_p$，而 $pP$ 不是积拓扑邻域。故 $x\mapsto x/p$ 不连续。

---
