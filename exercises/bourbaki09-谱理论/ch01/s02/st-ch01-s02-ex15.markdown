## 题面

设 A 为复幺赋范代数，其中仅有的左拓扑零因子是 0，仅有的右拓扑零因子也是 0。则 $A = C \cdot 1$。（若 $x \in A$，且 $\lambda$ 属于 $\mathrm{Sp}_{\widehat{\mathrm{A}}}(\boldsymbol{x})$ 的边界，则 $x - \lambda$ 是 $\widehat{A}$ 中的拓扑零因子，因而是 A 中的拓扑零因子，于是 $x = \lambda$。）

## 解答

在完备化中，任一元素 $x$ 的谱有边界点 $\lambda$。取预解点 $\lambda_n\to\lambda$。逆的范数趋无穷，否则 $x-\lambda$ 可由 Neumann 级数可逆。将逆归一化为单位向量 $y_n$，其左、右乘以 $x-\lambda$ 的范数都趋零。用 $A$ 的向量逼近 $y_n$ 后再归一化，此性质仍成立。因此 $x-\lambda$ 在 $A$ 中是拓扑零因子，按假设只能为零，故 $x$ 是标量。

---
