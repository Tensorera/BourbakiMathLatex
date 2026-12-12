## 题面

设 $\mathbf{X}$, $\mathbf{Y}$ 是两个拓扑空间，A 是 $\mathbf{X} \times \mathbf{Y}$ 的闭子集。若 $\mathfrak{B}(x)$ 是点 $x \in \mathbf{X}$ 的所有邻域所成的集，证明

$$
\bigcap_ {\mathbf {V} \in \mathfrak {B} (x)} \overline {{\mathrm{A} (\mathbf {V})}} = \mathrm{A} (x).
$$

给出积 $X \times Y$ 的一个开子集 B 的例子，使得

$$
\bigcap_ {\mathbf {V} \in \mathfrak {B} (x)} \overline {{\mathbf {B} (\mathbf {V})}}
$$

异于 $\mathbf{B}_{(x)}$。

## 解答

写 $A(V)=\{y:\exists t\in V,\ (t,y)\in A\}$。由于 $x\in V$，$A(x)$ 包含于所有 $\overline{A(V)}$。反之若 $y$ 在交中，则每个含 $(x,y)$ 的基本邻域 $V\times W$ 都遇 $A$，因为 $W$ 既是 $y$ 的邻域又必遇 $A(V)$。故 $(x,y)\in\overline A=A$。取 $B=\mathbb R\times(0,1)$，任一 $x$ 处的右侧交为 $[0,1]$，而截面为 $(0,1)$。

---
