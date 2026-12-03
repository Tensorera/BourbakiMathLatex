## 题面

设 E 是复希尔伯特空间，$\mathrm{B}=(e_{i})_{i\in\mathrm{I}}$ 是 E 的标准正交基。对每个 $i\in I$，记 $p_{i}$ 为像为 $Ce_{i}$ 的正交投影。

**a)** 设 K 是 E 的相对紧子集。对每个 $\varepsilon > 0$，存在 I 的有限子集 J，使得对每个 $x \in \mathbf{K}$，都有 $\|x - \sum_{i \in \mathbf{J}} p_j(x)\| \leqslant \varepsilon$。

**b)** 设 $u \in \mathcal{D}_{\mathrm{B}}(\mathrm{E})$，并记其特征值族为 $\lambda = (\lambda_{i})_{i \in \mathrm{I}}$。族 $(\lambda_{i} p_{i})$ 在赋予相对紧收敛拓扑的 $\mathcal{L}(\mathrm{E})$ 中可求和，且其和等于 u（参见 IV 第 147 页命题 1）。

## 解答

a) 对有限 $J\subset I$，令 $P_J=\sum_{i\in J}p_i$。$P_J$ 逐点强收敛到 $1$，且 $\|1-P_J\|\le1$。给 $\overline K$ 取有限的 $\varepsilon/2$-网，先选同一个有限 $J$ 使网点的尾项范数至多 $\varepsilon/2$，再用收缩估计即可。

b) 有限部分和为 $uP_J$，而 $\|ux-uP_Jx\|\le\|u\|\|(1-P_J)x\|$。由 a)，在每个相对紧集上一致收敛，正是所要求的可求和性和和值。

---
