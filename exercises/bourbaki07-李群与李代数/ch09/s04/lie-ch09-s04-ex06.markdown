## 题面

**第 6 题**

设 $\mathrm{H}$ 是 $\mathrm{G}$ 的包含 $\mathrm{N}_{\mathrm{G}}(\mathrm{T})$ 的闭子群。

**a)** 证明 H 等于它在 G 中的正规化子，且 $H/H_{0}$ 同构于 $W/W_{H_{0}}(T)$。

**b)** 证明 $\mathrm{R}(\mathrm{H}_{0},\mathrm{T})$ 在 W 下稳定。反之，若 K 是包含 T 的连通闭子群，且 $\mathrm{R}(\mathrm{K},\mathrm{T})$ 在 W 下稳定，则 K 的正规化子包含 T 的正规化子。

$c)$ 设 $\mathbf{G}$ 是概单的。证明 $\mathbf{H}$ 等于 $\mathrm{N_G(T)}$，或等于 $\mathbf{G}$，或者（在同构意义下）处于下列情形之一：

$\alpha$（相应地 $\alpha'$）$\mathrm{G} = \mathbf{Spin}(2l + 1, \mathbf{R})$（相应地 $\mathrm{G} = \mathbf{SO}(2l + 1, \mathbf{R})$），且 $\mathrm{H}_0$ 是 $\mathbf{R}^{2l + 1}$ 中某个非零向量的稳定子群，它同构于 $\mathbf{Spin}(2l, \mathbf{R})$（相应地 $\mathbf{SO}(2l, \mathbf{R})$）；

$\beta)$ $\mathrm{G} = \mathrm{U}(l,\mathbf{H})$，且 $\mathrm{H}_0$ 是由对角矩阵组成的子群 D；$\beta^{\prime})$ $\mathrm{G} = \mathrm{U}(l,\mathbf{H}) / \{\pm 1\}$，且 $\mathrm{H}_0 = \mathrm{D} / \{\pm 1\}$；

$\gamma)$ G 是 $\mathrm{F}_4$ 型的，且 $\mathrm{H}_0$ 同构于 Spin(8,R)；

$\delta)$ G 是 $\mathrm{G}_2$ 型的，且 $\mathrm{H}_0$ 是 §3 习题 7 中定义的子群（它同构于 $\mathbf{SU}(3,\mathbf{C})$）。

## 解答

a) \(T\subset H_0\)，是其中的极大环面。若 \(g\) 正规化 \(H\)，也正规化 \(H_0\)，故 \(gTg^{-1}\) 与 \(T\) 是 \(H_0\) 的两个极大环面。用 \(H_0\) 中元素左乘 \(g\) 修正可使它正规化 \(T\)，从而在 \(N_G(T)\subset H\) 中，故原 \(g\in H\)。同一论证对任意 \(g\in H\) 给 \(H=H_0N_G(T)\)，交为 \(N_{H_0}(T)\)，故 \(H/H_0\simeq W/W_{H_0}(T)\)。

b) \(N_G(T)\) 正规化 \(H_0\)，所以其根子系统 \(W\)-稳定。反之，连通 \(K\supset T\) 的复化 Lie 代数由 \(\mathfrak t_\mathbb C\) 和该子系统的根空间确定。若根子系统 \(W\)-稳定，则任意正规化 \(T\) 的元素保持该 Lie 代数，故正规化对应连通子群 \(K\)。

c) 由习题 5，\(H_0\) 的根集为空、全体或长根集。前两者给 \(H=N_G(T)\) 或 \(G\)。在后一情形，\(H=N_G(H_0)\)：正规化 \(H_0\) 的元素也可在 \(H_0\) 内调整为 \(N_G(T)\) 的元素。由模型逐型识别 \(H_0\)：

- \(B_l\) 的长根为 \(D_l\)，对应于 \(\mathrm{SO}(2l+1)\) 的一个单位向量稳定子 \(\mathrm{SO}(2l)\)，或自旋覆盖中的 \(\mathrm{Spin}(2l)\)。这些子群含相应 \(T\) 且具有正好所述根。
- \(C_l\) 的长根为 \(\{\pm2\epsilon_i\}\)，对应于任意单位四元数作为对角元的群 \(D=\mathrm{Sp}(1)^l\)，或中心商中的 \(D/\{\pm I\}\)。
- \(F_4\) 的长根为 \(D_4\)。群 \(F_4\) 的连接指标为 \(1\)。在标准坐标下其字符格为 \(\mathbb Z^4+\mathbb Z\frac12(1,1,1,1)\)，恰等于长根系统 \(D_4\) 的权格。故该连通子群是其单连通模型 \(\mathrm{Spin}(8)\)。
- \(G_2\) 中 §3 习题 7 的 \(\mathrm{SU}(3)\) 与 \(G_2\) 同秩。正规化其环面的元素送所固定的虚单位向量到正或负，故都正规化该子群。其根子系统为 \(W\)-稳定真子系统，按习题 5 是长根 \(A_2\)。所以它就是 \(H_0\)。

各模型中的连通子群包含同一极大环面，等根子集即等 Lie 代数，故以上识别给全体情形。

---
