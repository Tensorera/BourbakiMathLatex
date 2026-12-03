## 题面

设 $u$、$v$ 是 $\mathbf{S}_1$ 中满足 $\mathcal{I}(v / u) > 0$ 的两个点；定义族 $(a_j)_{j \in \mathbf{Z} / 4\mathbf{Z}}$，其中 $a_1 = u$、$a_2 = v$、$a_3 = -u$、$a_4 = -v$。记 $\mathrm{Q}_1$、$\mathrm{Q}_2$ 为线段 $[a_1, a_3]$ 和 $[a_2, a_4]$，它们位于单位圆盘 $\mathbf{B}_2$ 中，并置 $\mathrm{Q} = \mathrm{Q}_1 \cup \mathrm{Q}_2$。

**a)** 证明，对每个 $j \in Z/4Z$，存在唯一的 $A_{j} \in \pi_{0}(B_{2}-Q)$ 的道路连通分支，其闭包包含 $a_{j}$ 和 $a_{j-1}$。证明族 $(A_{j})$ 的并等于 $B_{2}-Q$。

置 $C = B_{2} \times [-1, 1]$、$N = (0, 0, 1)$、$S = (0, 0, -1)$。令 $f: [-1, 1] \to R_{+}$ 为连续映射，满足 $f(-1) = f(1) = 0$，且 $0 < f(t) < 1$ 对所有 $t \in ]-1; 1[$ 都成立。于是记 $L_{1}$、$L_{2}$ 为从 $[-1, 1]$ 到 C 的映射 $t \mapsto (ta_{1}, 0)$ 和 $t \mapsto (ta_{2}, f(t))$ 的像；最后置 $L = L_{1} \cup L_{2}$。

**b)** 证明 C-L 道路连通。

**c)** 若一条道路 $c$ 位于 $\mathbf{C} - \mathbf{L}$ 中，起点为 $\mathbf{N}$ 且终点为 $\mathbf{S}$，并且存在相邻道路 $c_1$、$c_2$ 位于 $\mathbf{B}_2$ 中，使得 $c$ 是由路径 $t \mapsto (c_1(t), 1)$、$t \mapsto (c_1(1), 1 - 2t)$ 和 $t \mapsto (c_2(t), -1)$ 拼接而成的，则称 c 为直的。证明此时 $c_1(1) \not\in \mathbb{Q}$；记 $\mathrm{A}_c$ 为包含该点的 $\mathbf{B}_2 - \mathbf{Q}$ 的道路连通分支。

**d)** 设 $c$ 和 $c'$ 是 $\mathrm{C} - \mathrm{L}$ 中起点为 $\mathrm{N}$、终点为 $\mathrm{S}$ 的道路；假设它们是直的。证明它们严格同伦，当且仅当 $\mathrm{A}_c = \mathrm{A}_{c'}$。

**e)** 对每个 $j \in \mathbf{Z}/4\mathbf{Z}$，令 $c_j$ 是 $C-L$ 中起点为 $N$、终点为 $S$ 的直道路，且满足 $A_{c_j} = A_j$。证明关系式

$$
[ c _ {1} ] [ c _ {4} ] ^ {- 1} = [ c _ {2} ] [ c _ {3} ] ^ {- 1}
$$

在群 $\pi_1(\mathrm{C} - \mathrm{L},\mathrm{N})$

**f)** 证明，从以 $x, y$ 为两个生成元的自由群到 $\pi_1(\mathrm{C} - \mathrm{L}, \mathrm{N})$ 的典范同态，将 $x$ 和 $y$ 分别映到 $[c_1][c_2]^{-1}$ 和 $[c_2][c_3]^{-1}$，是群同构。（将范坎彭定理应用于 $\mathrm{C} - \mathrm{L}$ 的覆盖，该覆盖由 $\mathbf{R}^3$ 中包含集合 $\{a_1, a_2, \mathrm{N}\}$ 中两点的三个向量平面所界定的八个闭集组成。）

## 解答

---
