## 题面

每个全序集 X，赋以两个拓扑 $\mathcal{C}_{+}(\mathbf{X})$ 、$\mathcal{C}_{-}(\mathbf{X})$ 之一（第 I 章，§ 2，习题 5），都是完全正规的。（若 A 与 B 是 X 的两个满足 $\mathbf{A} \cap \overline{\mathbf{B}} = \mathbf{B} \cap \overline{\mathbf{A}} = \emptyset$ 的子集，定义邻域 $V_{x}$ （$x$ 的，对每个 $x \in \mathbf{A}$ ），以及邻域 $W_{y}$ （$y$ 的，对每个 $y \in \mathbf{B}$ ），使得 $V_{x} \cap W_{y} = \emptyset$ 对所有 $x \in \mathbf{A}$ 及所有 $y \in \mathbf{B}$ 成立。）

## 解答

只证 $\mathcal C_+$，反转顺序即得 $\mathcal C_-$。若 $A,B$ 互相避开对方的闭包，对每个 $x\in A$ 取半开基本邻域 $V_x=[x,r_x[$ 避开 $B$（可用无穷端点表示终段），对每个 $y\in B$ 取 $W_y=[y,s_y[$ 避开 $A$。若 $x<y$，因 $y\notin V_x$，$V_x$ 的每点小于 $y$，故与 $W_y$ 不交；若 $y<x$，交换两者。这使 $\bigcup_xV_x$ 与 $\bigcup_yW_y$ 成为不交开邻域。序拓扑 Hausdorff，其更细的 $\mathcal C_+$ 亦然，由习题 3 c) 得完全正规。

---
