## 题面

\* 用 E 表示维数 $n$ 的实有限维希尔伯特空间，S 是 E 的单位球面，$m$ 是 S 上范数为 1 且在 E 的自同构群下不变的唯一正测度。把 S 看作一个由 $d(x, y) = \operatorname{Arc} \cos \langle x | y \rangle$ 定义距离的度量空间。对每个 $x \in S$ 与 $r \geqslant 0$，用 $\mathbf{B}(x, r)$ 表示 S 中所有满足 $d(x, y) \leqslant r$ 的点 y 组成的集；对 S 的每个子集 A 与每个实数 $r \geqslant 0$，用 $A_r$ 表示 S 中所有满足 $d(x, A) \leqslant r$ 的点 x 组成的集。

**a)** 给定 S 的两个闭子集 A 与 B，用 $\delta(A, B)$ 表示由所有实数 $r \geqslant 0$（满足 $A \subset B_r$ 与 $B \subset A_r$）组成的集的下确界。证明 $\delta$ 是 S 的所有闭子集组成的集 $\mathcal{F}$ 上的一个距离，且 $\mathcal{F}$ 对此距离是紧度量空间。证明映射 $A \mapsto m(A)$（从 $\mathcal{F}$ 到 $\mathbf{R}$ 中）是上半连续的。

**b)** 设 $x_0$ 是 $S$ 中的一点，设 $H$ 是 $E$ 中正交于 $x_0$ 的超平面，$x_1$ 是 $H$ 中的一点，$\gamma$ 是联结 $x_0$ 与 $-x_0$ 且过 $x_1$ 的圆弧，即 $S$ 中所有形如 $x_0 \sin \theta + x_1 \cos \theta$ 的点（$|\theta| \leqslant \pi / 2$）组成的集。对每个 $y \in \gamma$，令 $H_y = H + y$ 与 $S_y = S \cap H_y$；用 $m_y$ 表示 $S_y$ 上范数为 1 的唯一正测度，它在 $E$ 的所有使 $x_0$ 不动的自同构组成的群下不变。

设 A 是 S 的一个闭子集，$\gamma'$ 是 $\gamma$ 中所有使 $A \cap S_{p}$ 非空的点组成的集。对每个 $y \in \gamma'$，存在唯一的实数 $r(y)$，使得 $0 \leqslant r(y) \leqslant \pi$ 且 $m_{y}(A \cap S_{y}) = m_{y}(B(y, r(y)) \cap S_{y})$；用 $s_{\gamma}(A)$ 表示诸集 $B(y, r(y)) \cap S_{y}$（当 y 取遍 $\gamma'$ 时）的并。证明 $s_{\gamma}(A)$ 是闭的，且 $m(A) = m(s_{\gamma}(A))$。

**c)** 对 S 的每个闭子集 A，$r(\mathbf{A})$（由所有实数 $r \geqslant 0$（对之存在 $x \in S$ 满足 $\mathbf{A} \subset \mathbf{B}(x, r)$）组成的集的下确界）称为 A 的半径。用 $\mathbf{M}(\mathbf{A})$ 表示 S 的所有闭子集 C（满足 $m(\mathbf{C}) = m(\mathbf{A})$ 且 $m(\mathbf{C}_{\varepsilon}) \leqslant m(\mathbf{A}_{\varepsilon})$（对每个 $\varepsilon > 0$））组成的集。证明：对 S 的闭子集的每个对 (A, B)，下列条件等价：

**(i)** $m(\mathbf{A}) = m(\mathbf{B})$ 且 $\mathbf{B}$ 形如 $\mathbf{B}(x,r)$（其中 $x\in \mathbf{S}$ 与 $r\geqslant 0$）

**(ii)** $\mathbf{B} \in \mathbf{M}(\mathbf{A})$ 且 $r(\mathbf{B}) \leqslant r(\mathbf{C})$ 对每个子集 $\mathbf{C}$（$\mathbf{A}$ 的，属于 $\mathbf{M}(\mathbf{A})$）成立。（对 $n$ 用归纳法，由 $b$ ) 推出 $s_{\gamma}(\mathbf{A})$ 属于 $\mathbf{M}(\mathbf{A})$，对每个闭子集 $\mathbf{A}$（$\mathbf{S}$ 的）都如此；若 $r > 0$ 满足 $\mathbf{A} \subset \mathbf{B}(x_1, r)$，证明 $\mathbf{B}(x_1, r)$ 在 $\mathbf{S}$ 中的边界上的每个点，凡属于 $s_{\gamma}(\mathbf{A})$ 者，也属于 $\mathbf{A}$。）

## 解答

---
