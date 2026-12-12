## 题面

在 R 上的 Hausdorff 拓扑向量空间 E 中，设 A 是紧凸集，B 是闭的凸有界集。证明：并 $A \cup B$ 的凸包 C 是闭集。（考虑 C 的闭包中不属于 A 的一点 z，并化归到 z = 0 的情形。注意存在 0 的一个邻域 V 和一个数 $\alpha < 1$ ，使得关系式 $0 \leqslant \lambda \leqslant 1$ 、$x \in A$ 、$y \in B$ 、$\lambda x + (1 - \lambda)y \in V$ 蕴含 $\lambda \leqslant \alpha$ 。然后，对 0 的每个邻域 W，考虑三元组 $(\lambda, x, y)$ （满足 $\lambda x + (1 - \lambda)y \in W$ 、$0 \leqslant \lambda \leqslant 1$ 、$x \in A$ 、$y \in B$ ）全体所成的集。）

## 解答

因为 $A,B$ 都凸，$C=\{t x+(1-t)y:0\le t\le1,\ x\in A,\ y\in B\}$（若一集为空则结论立即成立）。设 $z_i=t_ix_i+(1-t_i)y_i\to z$。由 $[0,1]\times A$ 紧，沿子网可设 $t_i\to t$、$x_i\to x\in A$。若 $t=1$，由 $B$ 有界及 III.37 页习题 1 a)，$(1-t_i)y_i\to0$，故 $z=x\in C$。若 $t<1$，则最终 $1-t_i\ne0$，且
$$
y_i=(z_i-t_ix_i)/(1-t_i)\longrightarrow (z-tx)/(1-t).
$$
$B$ 闭，故此极限 $y$ 属于 $B$，于是 $z=tx+(1-t)y\in C$。这证明 $C$ 闭。

---
