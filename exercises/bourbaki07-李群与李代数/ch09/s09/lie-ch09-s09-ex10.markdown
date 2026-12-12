## 题面

**第 10 题**

设 $G$ 是由下列矩阵组成的 $\mathbf{GL}(3,\mathbf{R})$ 的李子群：

$\left(\begin{array}{ccc}1 & a & b \\ 0 & 1 & 0 \\ 0 & 0 & 1\end{array}\right), a, b \in \mathbf{R}.$ 证明，对 $G$ 在

$\mathbf{R}^3$ 上的恒等表示，轨道类型的个数是无限的。

## 解答

矩阵作用为 $(x,y,z)\mapsto(x+ay+bz,y,z)$，故 $(x,y,z)$ 的固定子由 $ay+bz=0$ 给出。取 $(0,1,t)$，随 $t\in\mathbb R$ 变化得到两两不同的直线子群 $\{(a,b):a+tb=0\}$。$G$ 为加法群 $\mathbb R^2$，是交换群，不同子群不共轭。轨道类型因而无穷。

---
