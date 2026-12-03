## 题面

**a)** 设 $\mathrm{G} = \mathbf{R}$ 。集合 $\operatorname{Pos}_1(\mathrm{G})$ 在弱拓扑下不是紧的。

**b)** 设 G = R/Z。$\operatorname{Pos}_{\leqslant1}(\mathbf{G})$ 上的弱拓扑与紧收敛拓扑不一致。

## 解答

这里弱拓扑是 $\sigma(L^\infty(G),L^1(G))$。

**(a)** 在 $\mathbb R$ 上取特征标 $x\mapsto e^{inx}$，其单位元值均为 $1$，所以属于 $\operatorname{Pos}_1$。由 Riemann–Lebesgue 定理它们弱星趋向零，但零不在该集合中。所以该集合不是 Hausdorff 弱星空间中的闭集，也不可能紧。

**(b)** 在 $\mathbb R/\mathbb Z$ 上取 $x\mapsto e^{2\pi i n x}$，同样由 Riemann–Lebesgue 弱星趋于零，且序列和极限均在 $\operatorname{Pos}_{\le1}$ 中。然而单位元的值恒为 $1$，不能紧收敛到零（甚至不能在单点 $\{0\}$ 上收敛）。故两拓扑不相同。

---
