## 题面

**第 4 题**

设 $n$ 为整数 $\geq 2$。

**a)** 设 $g \in \mathbf{O}(2n, \mathbf{R})$ 且 $\det g = -1$；证明 $\operatorname{Int} g$ 这一 $\mathbf{O}(2n, \mathbf{R})$ 的自同构诱导出 $\mathbf{SO}(2n, \mathbf{R})$ 的一个非内自同构。

**b)** 当 $n \geq 2$ 时，群 $\operatorname{Aut}(\mathbf{SO}(2n, \mathbf{R}))$ 等于 $\operatorname{Int}(\mathbf{O}(2n, \mathbf{R}))$（它同构于 $\mathbf{O}(2n, \mathbf{R}) / \{\pm I_{2n}\}$）。

**c)** 对 $\mathbf{Spin}(2n,\mathbf{R})$ 与 $\mathbf{SO}(2n,\mathbf{R})/\{\pm I_{2n}\}$ 建立类似的结果。若 n 为偶数且 $\neq 2$，则群 $\mathbf{Spin}(2n,\mathbf{R})/\{1,\varepsilon\}$（§3，习题 5）的每个自同构都是内自同构。

## 解答

a) 若反定向 \(g\) 在 \(\mathrm{SO}(2n)\) 上的共轭等于由 \(h\in\mathrm{SO}(2n)\) 所给，则 \(h^{-1}g\) 中心化 \(\mathrm{SO}(2n)\)。后者在标准实表示上的正交交换子仅 \(\{\pm I\}\)（例如与各坐标平面旋转交换可直接核对）。两者在偶维行列式均为正，矛盾。

b) 对连通紧半单群，自同构提升到单连通覆盖，外类恰是保持中心核的图自同构。对 \(n\ne4\)，\(D_n\) 的图群为 \(C_2\)（包括 \(D_2=A_1+A_1\) 的因子交换及 \(D_3=A_3\)），由 a) 已实现全部。对 \(n=4\)，三重对称群 \(\mathfrak S_3\) 忠实置换 \(\mathrm{Spin}(8)\) 的三个非单位中心元：可从 \(P/Q\) 的向量与两个旋量类的置换及其对偶看出。因此保持 \(\mathrm{Spin}(8)\to\mathrm{SO}(8)\) 的核 \(\{\pm1\}\) 的图群仍为二阶，亦由 a) 给出。结合内类及核 \(\{\pm I\}\)，即得 \(O(2n)/\{\pm I\}\) 的结论。

c) 对单连通自旋群，所有图自同构都可积分；对伴随商 \(\mathrm{SO}(2n)/\{\pm I\}\)，它们都可下降。两群的外群都是 \(C_2\) 当 \(n\ne4\)，并在 \(n=4\) 为 \(\mathfrak S_3\)（此时正交共轭仅给其中二阶部分）。若偶 \(n\ge6\)，非平凡图对称由反定向正交变换诱导，它把体积元 \(\varepsilon\) 变为 \(-\varepsilon\)，故不保持 \(\{1,\varepsilon\}\)，没有非平凡外类下降。题面仅排除 \(n=2\) 仍过强：\(n=4\) 时 \(\mathfrak S_3\) 中稳定 \(\varepsilon\) 的子群也有阶 \(2\)，给半旋量商的非内自同构；该商还可由三重对称识别为 \(\mathrm{SO}(8)\)。故原结论须排除 \(n=4\)。

---
