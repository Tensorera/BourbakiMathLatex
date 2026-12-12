## 题面

给出一个 Hausdorff 局部凸空间族 $(\mathrm{E}_{i})_{i\in\mathrm{I}}$ 的例子，使得从 $\bigoplus_{i\in I} E_{i}^{\prime}$ 到 $P = \prod_{i\in I} E_{i}$ 的对偶上的典范映射不是从诸 $E_{i}^{\prime}$（赋以弱拓扑 $\sigma(\mathrm{E}_{i}^{\prime}, \mathrm{E}_{i})$）的拓扑直和到对偶 $P^{\prime}$（赋以 $\sigma(\mathrm{P}^{\prime}, \mathrm{P})$）上的同构。

## 解答

取 $I=\mathbb N$，每个 $E_i=\mathbb R$。代数上，$P'$ 正是有限支集族，因为任一乘积拓扑的连续线性型只依赖于有限坐标。每个 $E_i'$ 的弱拓扑为通常实数拓扑，所以其拓扑直和是 $\mathbb R^{(\mathbb N)}$ 的最细局部凸拓扑。它包含连续范数 $\|x\|_1=\sum_i|x_i|$。但 $P'$ 的弱拓扑 $\sigma(\mathbb R^{(\mathbb N)},\mathbb R^{\mathbb N})$ 的每个零邻域都含有限组方程的共同核，其中有非零直线，所以 $\|\cdot\|_1$ 不连续。因此同一个代数同构并非给定拓扑间的同构。

---
