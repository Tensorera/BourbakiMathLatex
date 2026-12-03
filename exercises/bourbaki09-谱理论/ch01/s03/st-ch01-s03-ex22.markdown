## 题面

在以下习题中，所考虑的代数除特别声明外均以 C 为基域。

设 $\Omega$ 为 $\mathbf{C}^n$ 的一个紧子集。映射

$$
(z _ {1}, \ldots , z _ {n}) \longmapsto (z _ {1}, \ldots , z _ {n}, \overline {{z}} _ {1}, \ldots , \overline {{z}} _ {n})
$$

是从 $\Omega$ 到 $\mathbf{C}^{2n}$ 中的一个紧的多项式凸子集上的同胚。（设 $A = \mathcal{C}(\Omega)$，$z_i$ 为 $\mathbf{C}^n$ 上的坐标函数。则 $(z_i|\Omega, \overline{z}_i|\Omega)_{1 \leqslant i \leqslant n}$ 是 A 的一个拓扑生成组，而所考虑的映射就是由这个拓扑生成组定义的、从 $X(A) = \Omega$ 到 $\mathbf{C}^{2n}$ 中的映射。）

## 解答

映射连续且单射，紧性给到其像 $K$ 的同胚。设 $(a,b)$ 在 $K$ 的多项式凸包中。对每个 $j$，多项式 $z_j+w_j$ 及 $i(z_j-w_j)$ 在 $K$ 上都取实值。紧实轴子集的平面多项式凸包含于实轴（用实系数区间或复指数的多项式近似分离），故 $a_j+b_j$ 和 $i(a_j-b_j)$ 均实，从而 $b=\bar a$。若 $a\notin\Omega$，多项式 $\sum_j(z_j-a_j)(w_j-\bar a_j)$ 在 $K$ 上实且有正最小值（等于到 $a$ 距离的平方），而在 $(a,\bar a)$ 为零。正实紧区间是多项式凸的，故不可能。于是凸包恰为 $K$。

---
