## 题面

拓扑群 G 上左一致结构与右一致结构的定义，只用到 G 中 e 的邻域滤子 B 的性质 $(\mathbf{GV}_{\mathbf{I}})$ 与 $(\mathbf{GV}_{\mathbf{II}})$ 。设 B 是满足这两条公理但不一定满足公理 $(\mathbf{GV}_{\mathbf{III}})$ 的一个滤子，试证左一致结构与右一致结构分别相容于 §1 习题 5 a) 中定义的拓扑 $C_{s}$ 与 $C_{d}$ 。

## 解答

对对称的 $V\in\mathfrak B$，分别考虑
$$
L_V=\{(x,y):x^{-1}y\in V\},\qquad R_V=\{(x,y):yx^{-1}\in V\}.
$$
前述两个公理使对称成员构成基，并使每个成员含 $e$（可缩小到 $UU^{-1}$，其含 $e$）。故这些关系含对角线、对有限交稳定、对逆关系稳定。若 $UU\subset V$，则 $L_U\circ L_U\subset L_V$，也有 $R_U\circ R_U\subset R_V$，由群乘法逐项即知。这便分别给出一致结构。在 $x$ 处，两类一致邻域的截面分别为 $xV$ 和 $Vx$，故其诱导拓扑正是 $\mathcal C_s,\mathcal C_d$。

---
