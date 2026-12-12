## 题面

在 Exer. 27 a) 的假设下，再假设存在一个 μ-可积的 G-铺砌集 F。

**a)** 对于定义在 X 上的每个 $\mu$-可积数值函数 $f \geqslant 0$，置 $\widetilde{f}(x) = \sum_{s \in G} f(sx)$，从而 $\int_{F} \widetilde{f}(x) d\mu(x) = \int_{X} f(x) d\mu(x)$（§2, No. 10, Prop. 15）。令 $(f_i)_{1 \leqslant i \leqslant n}$ 为数值函数 $\geqslant 0$、$\mu$-可积于 X 的一个族；当 $i \neq j$ 时，置

$$
m _ {i j} = \int_ {\mathbf {F}} \widetilde {f} _ {i} (x) \widetilde {f} _ {j} (x) d \mu (x),
$$

并令 $c_{i} = \sup_{x\in X}\widetilde{f}_{i}(x)$。证明至少存在一对不同的指标 $(i,j)$，使得

$$
m _ {i j} \geqslant \frac {1}{n (n - 1) \mu (\mathrm{F})} \left(\left(\sum_ {i = 1} ^ {n} \int_ {\mathrm{X}} f _ {i} (x) d \mu (x)\right) ^ {2} - \mu (\mathrm{F}) \sum_ {i = 1} ^ {n} c _ {i} \int_ {\mathrm{X}} f _ {i} (x) d x\right).
$$

（利用 Cauchy-Schwarz 不等式从下方估计和 $\sum_{i\neq j}m_{ij}$。）由此推出：若 $(\mathrm{A}_i)_{1\leqslant i\leqslant n}$ 是 $\mu$-可积的 G-填充集的有限族，且

$$
\sum_ {i = 1} ^ {n} \mu (\mathrm{A} _ {i}) > \mu (\mathrm{F}),
$$

则存在一对不同的指标 $(i,j)$ 以及 $s\in G$，使得 $\mu (\mathrm{A}_is\cap \mathrm{A}_j) > 0$。b) 若 $\mathbf{G}_0$ 是 $G$ 的有限指数子群，且 $(G:\mathbf{G}_0) = h$，且 $(s_1,\ldots ,s_h)$ 是 $\mathbf{G}_0$ 在 $G$ 中的右陪集代表元系，则 $\mathrm{F_0} = \bigcup_{1\leqslant i\leqslant h}s_i\mathrm{F}$ 是一个 $G_{0}$-铺砌集。

**c)** 在 $\mathbf{X} = \mathbf{R}^n$ 中，令 $\mathbf{A}$ 为内部非空的对称闭凸集；令 $u_i : (x_j) \mapsto \sum_{j=1}^{n} c_{ij} x_j$ 为 $m$ 个定义在 $\mathbf{X}$ 上的线性型，其整数系数为 $c_{ij} (m < n)$。

证明，对每个整数 $p \geqslant 1$ 以及每个数 $r \geqslant 0$，若满足 $\mu(A)r^n \geqslant 2^n p^m$，则存在一个异于 0 的点 $x \in rA \cap Z^n$，并且 $u_i(x) \equiv 0 \pmod{p}$ 对 $1 \leqslant i \leqslant m$ 成立（将 Minkowski 定理（Exer. 27 c)）应用于子群 $G_0$，它是 $Z^n$ 的子群，由 $z \in Z^n$ 中满足 $u_i(z) \equiv 0 \pmod{p}$ 对 $1 \leqslant i \leqslant m$ 成立的元素构成，并利用 $b$）。特殊情形：当 $n = 2$、$m = 1$ 且 A 由 $|x_1| \leqslant 1$、$|x_2| \leqslant 1$ 定义时（Thue 定理）。

## 解答

**(a)** 记 $g_i=\widetilde f_i$、$b_i=\int_X f_i=\int_F g_i$。$F$ 的测度正，因为其可数平移覆盖且 $\mu\ne0$。对 $n\ge2$，Cauchy–Schwarz 给
\[
\int_F\left(\sum_i g_i\right)^2\ge \frac{(\sum_i b_i)^2}{\mu(F)}.
\]
同时 $\int_F g_i^2\le c_i b_i$。如果某 $c_i b_i=+\infty$，题给下界为 $-\infty$，无内容；若 $b_i=0$ 则该项可直接去掉（$g_i=0$ 几乎处处）。其余情形，展开平方减去各对角项，再除以有序对数 $n(n-1)$，即至少有一对达到题给下界。若交叉项本身无穷，结论当然也成立。

对填充集取 $f_i=1_{A_i}$。每个 $g_i\le1$，因为同一点的两个不同变换若都落在同一个填充集中，会违反填充性质。故 $\sum_i b_i>\mu(F)$ 时得到某 $m_{ij}>0$。展开两个可数和，由 Tonelli 有某 $s,t\in G$ 使 $F\cap s^{-1}A_i\cap t^{-1}A_j$ 具有正测度。用 $t$ 平移，得到 $\mu((ts^{-1})A_i\cap A_j)>0$，即题意的某群平移与 $A_j$ 正相交。

**(b)** 将右陪集写为 $G_0s_i$，则所有 $G_0$ 平移 $s_iF$ 正好把所有 $G$ 平移 $F$ 各列出一次。后者两两不交且覆盖全空间。故 $F_0=\bigcup_i s_iF$ 的 $G_0$ 平移也两两不交且覆盖。它可积且 $\mu(F_0)=h\mu(F)$。

**(c)** 映射 $\mathbf Z^n\to(\mathbf Z/p\mathbf Z)^m$，$z\mapsto(u_i(z)\bmod p)_i$ 的核 $G_0$ 的指数等于其像大小，故 $\le p^m$。又核含 $p\mathbf Z^n$，所以是满秩格。由 (b) 应用于 $\mathbf Z^n$ 的单位方块，$G_0$ 的协体积就是指数。因 $rA$ 的体积为 $r^n\mu(A)\ge2^n p^m$，Minkowski 定理给 $rA\cap G_0$ 的非零点，即满足所有同余式。（尺度为零时集合为单点，体积条件不成立。）

特别地 $n=2,m=1$、$A=[-1,1]^2$，取 $r=\sqrt p$，便存在不全为零的整数 $x_1,x_2$，各绝对值 $\le\sqrt p$，且 $c_{11}x_1+c_{12}x_2\equiv0\pmod p$，即相应的 Thue 定理。

---
