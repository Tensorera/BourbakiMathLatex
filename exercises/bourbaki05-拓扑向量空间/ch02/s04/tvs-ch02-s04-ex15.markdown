## 题面

设 I 是一个无穷不可数集。设 $\mathfrak{F}(\mathrm{I})$ 是 I 的有限子集所成的族，E 是直和空间 $\mathbf{R}^{(I)}$。对每个 $J \in \mathfrak{F}(\mathrm{I})$，设 $F_{J}$ 是 E 的子空间 $\mathbf{R}^{\mathrm{J}}$（指标属于 J 的诸因子之积，赋以乘积拓扑）；设 $g_{J}$ 是 $F_{J}$ 到 E 中的典范单射。证明：存在一个拓扑 $\mathcal{T}_0$（$E$ 上的），它与 $E$ 的向量空间结构相容，使诸 $g_{J}$ 连续，且严格细于最细局部凸拓扑 $\mathcal{T}$（它使诸 $g_{J}$ 连续）。（注意：集 $V$——由点 $x = (\xi_{t})_{t\in I}$（$E$ 中满足 $\sum_{i\in I}|\xi_i|^{1 / 2}\leqslant 1$ 的）组成——是某个与向量

空间结构相容的拓扑的 0 的邻域，且该集不含任何吸收的对称凸集。）

## 解答

令 $P(x)=\sum_{i\in I}|\xi_i|^{1/2}$，和始终有限。$d(x,y)=P(x-y)$ 是平移不变度量，且 $P(\lambda x)=|\lambda|^{1/2}P(x)$，所以其拓扑 $\tau_P$ 与向量结构相容：加法用三角不等式，乘法用该齐次式和分项估计。每个有限坐标空间在此度量下仍有通常拓扑，故 $g_J$ 连续。令 $\mathcal T_0=\mathcal T\vee\tau_P$；拓扑的上确界仍与向量空间结构相容（共同基本邻域用有限交），并且仍使各 $g_J$ 连续。

$V=\{P\le1\}$ 是 $\mathcal T_0$ 零邻域，却不含任何吸收的对称凸集 $W$。否则可选 $\varepsilon_i>0$ 使 $\varepsilon_i e_i\in W$。有一个共同下界 $\varepsilon>0$ 对无限多个指标成立（如第 11 题）。取其中 $m$ 个指标，平均相应 $m$ 点，所得点在 $W$，但 $P\ge m(\varepsilon/m)^{1/2}=\sqrt{m\varepsilon}>1$ 当 $m$ 充分大。于是 $V$ 不是 $\mathcal T$ 零邻域，证明严格变细。

---
