## 题面

设 $\mathbf{A}$ 是 $\mathbf{R}^n$ 中一个闭凸集，$x_0$ 是 $\complement \mathbf{A}$ 的一点；把 $\mathbf{R}^n$ 中的欧氏距离记作 $d$。

**a)** 不用 II, 第 36 页的 th. 1，证明：存在一点且仅一点 $x \in \mathbf{A}$，使 $d(x_0, x) = d(x_0, \mathbf{A})$，且与连接 $x_0$ 与 $x$ 的直线正交且过 $x$ 的超平面是 $\mathbf{A}$ 的一个支承超平面。

**b)** 当空间 E 为有限维时，由 a) 给出 II, 第 36 页 th. 1 的一个新证明。（化归到 M 为 A 的边界点 $x_{0}$ 的情形；注意 $x_{0}$ 与 A 的诸支承超平面的距离的下确界为零，并利用 $S_{n-1}$ 的紧性。）

## 解答

**a)** 取任一点 $a\in A$，限制到以 $x_0$ 为中心、半径 $\|a-x_0\|$ 的闭球中取极小值；此闭截面紧，故有最近点 $x$。若有两个不同最小点，由平方范数的平行四边形恒等式，中点严格更近，矛盾。任给 $y\in A$，$x+t(y-x)\in A$ 对 $0<t<1$，故
$$
0\le \|x+t(y-x)-x_0\|^2-\|x-x_0\|^2
= -2t\langle x_0-x,y-x\rangle+t^2\|y-x\|^2 .
$$
除以 $t$ 并令 $t\downarrow0$，得 $\langle x_0-x,y-x\rangle\le0$。故正交超平面支承 $A$。

**b)** 欲证明有限维时开凸集 $U$ 与不交的仿射流形 $M$ 有不交于 $U$ 的超平面包含 $M$，先商去 $M$ 的方向空间。商映射开，投影后 $U$ 仍为开凸集，$M$ 变为一点 $x_0\notin U$。若 $x_0\notin\overline U$，令单位法向 $u$ 由 a) 的最近点指向 $x_0$，再把支承超平面平移到过 $x_0$ 即可。若 $x_0\in\partial U$，由 $\operatorname{int}\overline U=U$，取 $x_j\notin\overline U$ 趋于 $x_0$。对 $\overline U$ 取最近点 $a_j$，则 $\|a_j-x_j\|\le\|x_0-x_j\|\to0$，于是 $a_j\to x_0$。单位法向量有子列趋于单位向量 $u$。a) 的不等式逐点取极限得 $\langle u,y-x_0\rangle\le0$ 对 $y\in\overline U$。开集 $U$ 不能含该超平面上的点，故此平面所求。拉回商映射，得到原结论。

---
