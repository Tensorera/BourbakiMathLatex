## 题面

设 m 是 $\geqslant 1$ 的整数，令 $(\theta_{j})_{1\leqslant j\leqslant m}$ 是实数序列，满足 $0\leqslant\theta_{1}<\theta_{2}<\cdots<\theta_{n}<2\pi$。对 $j\in Z/mZ$，置 $a_{j}=\exp(i\theta_{k})$，其中 k 是属于类 j 的 $\{1,\ldots,n\}$ 中唯一元素；再记 $Q_{j}$ 为线段 $[0,a_{j}]$，它位于 $B_{2}$ 中。最后置 $Q=Q_{1}\cup\cdots\cup Q_{m}$。

**a)** 对 $j \in Z/mZ$，证明存在唯一的 $A_{j}$，它是 $B_{2}-Q$ 的道路连通分支，并包含所有 $b \in S_{1}$，其中满足 $\mathcal{I}(b/a_{j}) > 0$ 且 $\mathcal{I}(b/a_{j+1}) < 0$。证明族 $(A_{j})$ 的成员两两不交，且其并等于 $B_{2}-Q$。

**b)** 置 $C = B_{2} \times [-1, 1]$、$N = (0, 0, 1)$、$S = (0, 0, -1)$，$L = Q \times \{0\}$。若 $C-L$ 中一条起点为 N、终点为 S 的道路 c 满足存在相邻的道路 $c_{1}$、$c_{2}$ 位于 $B_{2}$ 中，使得 c 是由路径 $t \mapsto (c_{1}(t), 1)$、$t \mapsto (c_{1}(1), 1 - 2t)$ 和 $t \mapsto (c_{2}(t), -1)$ 拼接而成的，则称其为直的。证明此时 $c_{1}(1) \notin Q$；记 $A_{c}$ 为包含该点的 $B_{2}-Q$ 的道路连通分支。

**c)** 令 c 和 $c'$ 是 $C-L$ 中起点为 N、终点为 S 的道路；假设它们是直的。证明它们严格同伦，当且仅当 $A_{c} = A_{c'}$。

**d)** 对每个 $j \in \mathbf{Z}/m\mathbf{Z}$，令 $c_j$ 是 $C-L$ 中起点为 N、终点为 S 的直圈，且满足 $\mathrm{A}_{c_j} = \mathrm{A}_j$。证明从自由群 $\mathrm{F}(\mathbf{Z}/m\mathbf{Z})$ 到 $\pi_1(\mathrm{C}-\mathrm{L},\mathrm{N})$ 的同态将 $x_j$ 映为 $[c_j][c_{j+1}]^{-1}$，对每个 $j \in \mathbf{Z}/m\mathbf{Z}$，它是满射，且其核是包含乘积 $x_1x_2 \ldots x_m$ 的最小正规子群。

## 解答

---
