## 题面

设 A 为赋范代数，R 为其根。

**a)** 若 $x \in R$，则 x 是拟幂零元。（我们有 $\mathrm{Sp}_{\mathrm{A}}^{\prime}(x) = \{0\}$，从而更有 $\mathrm{Sp}_{\widehat{\mathrm{A}}}^{\prime}(x) = \{0\}$。）

**b)** 假设 A 是 Banach 代数。设 I 为 A 的一个左理想，其所有元素都是拟幂零元。则 $I \subset R$（可以假设 A 有单位元。若 $x \in R$ 且 $a \in A$，则有 $\mathrm{Sp}_{\mathrm{A}}(ax) = \{0\}$，因而 1 - ax 可逆；从而 $x \in R$。

## 解答

a) Jacobson 根的元素在单位化中扩张谱仅为零：对 $\lambda\ne0$，$1-\lambda^{-1}x$ 可逆。到完备化后这些逆仍存在，故谱半径为零。

b) 若 $x\in I$，在含幺化中对任意 $a$ 有 $ax\in I$，故 $ax$ 拟幂零。完备性给 $1-ax$ 可逆（几何级数收敛，由谱半径公式），对全部 $a$ 成立即是 Jacobson 根判别。单位化后再与 $A$ 相交得非幺版本。

---
