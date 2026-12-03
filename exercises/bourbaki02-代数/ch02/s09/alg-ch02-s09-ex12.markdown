## 题面

设 $\mathbf{P}(\mathbf{V})$ 是一个有限维数 $n$ 的（左）射影空间（在域 $\mathbf{K}$ 上）。证明在 $\mathbf{P}(\mathbf{V})$ 的射影超平面所成的集上存在一个 $n$ 维（右）射影空间结构（在 $\mathbf{K}$ 上），它典范同构于 $\mathbf{P}(\mathbf{V}^*)$ 的结构（ $\mathbf{V}^*$ 是 $\mathbf{V}$ 的对偶）。若 $\mathbf{M}$ 是维数为 $r < n$ 的一个线性簇（在 $\mathbf{P}(\mathbf{V})$ 中），推出一个 $(n - r - 1)$ 维射影空间结构（在包含 $\mathbf{M}$ 的射影超平面所成的集上）。特别地，若 $\mathbf{M}$ 的维数为 $n - 2$ ，可以定义交比 $\begin{bmatrix} \mathrm{H}_1 & \mathrm{H}_2 \\ \mathrm{H}_4 & \mathrm{H}_3 \end{bmatrix}$ —— 包含 M 的不同超平面的四元组 $(\mathrm{H}_1, \mathrm{H}_2, \mathrm{H}_3, \mathrm{H}_4)$ 的交比。证明若 $\mathbf{D} \subset \mathbf{P}(\mathbf{V})$ 是一条与 M 不相交的直线，而 $a_i$ 是 D 与 $\mathrm{H}_i$ 的交点 ( $1 \leqslant i \leqslant 4$ )，则

$$
\left[ \begin{array}{c c} a _ {1} & a _ {2} \\ a _ {4} & a _ {3} \end{array} \right] = \left[ \begin{array}{c c} \mathrm{H} _ {1} & \mathrm{H} _ {2} \\ \mathrm{H} _ {4} & \mathrm{H} _ {3} \end{array} \right].
$$

## 解答

设 $V$ 是左 $K$ 空间，$V^*$ 为其右对偶。每个射影超平面是某非零线性形式的核的射影化。两个非零形式核相同，当且仅当它们彼此差一个非零右标量，因为它们都在同一个一维商空间上给出同构。因此超平面集典范等同于 $\mathbf P(V^*)$，维数为 $n$。

设 $M=\mathbf P(W)$，则包含 $M$ 的超平面对应于消去 $W$ 的非零形式的右直线。该形式空间同构于 $(V/W)^*$，维数为 $n-r$，故其射影维数是 $n-r-1$。

特别地，若 $r=n-2$，一条与 $M$ 不相交的射影直线来自一个二维补空间 $U$，即 $V=W\oplus U$。消去 $W$ 的形式限制到 $U$ 就是 $U^*$。令 $a_1,a_2,a_3,a_4$ 分别由 $u,v,u+v,u+\xi v$ 代表。取 $U$ 上的形式 $\ell_1,\ell_2$，使 $\ell_1(u)=0,\ell_1(v)=1$，$\ell_2(u)=-1,\ell_2(v)=0$。前两点的核对应 $\ell_1,\ell_2$，第三、第四点分别对应 $\ell_1+\ell_2$ 和 $\ell_1+\ell_2\xi$，最后一点因为 $-\xi+\xi=0$。这是右射影直线中的标准交比表达，参数仍为 $\xi$。取共轭类后两交比相等。

---
