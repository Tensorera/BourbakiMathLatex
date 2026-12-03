## 题面

仅在习题 1 至 5 中，K 表示一个完备的非阿基米德、非离散的赋值域，其赋值记为 $x \mapsto |x|$ 。我们还用 $\mathrm{G} \subset \mathbf{R}_{+}^{*}$ 表示 $\mathrm{K}^{*}$ 在映射 $x \mapsto |x|$ 下的像。所考虑的巴拿赫空间都是 $\mathrm{K}$ 上的巴拿赫空间。

我们沿用上一习题的记号。

**a)** 设 $v \in \mathcal{L}^c(\mathrm{E})$ 。形式级数 $\det(1 - tv)$ 的收敛半径是无穷大。

**b)** 设 $(v_{n})_{n\in\mathbf{N}}$ 是 $\mathcal{L}^{c}(\mathrm{E})$ 中收敛于 $v\in\mathcal{L}^{c}(\mathrm{E})$ 的一个序列。形式级数序列 $\det(1-tv_{n})$ 对于形式级数系数的逐点收敛拓扑收敛于 $\det(1-tv)$。

**c)** 设 $v \in \mathcal{L}^{c}(E)$ 。对 K 的每个扩张 L 和每个 $x \in L$，我们用 $\det(1 - xv)$ 表示形式幂级数 $\det(1 - tv)$ 在 x 处的值，它由 a) 良定义。我们有 $\det(1 + u)\det(1 + v) = \det(1 + u + v + u \circ v)$ 。

**d)** 设 J 是一个集合，$\mathrm{F} = \mathcal{C}_{0}(\mathrm{J})$ 。对所有 $u \in \mathcal{L}^{\mathrm{c}}(\mathrm{E};\mathrm{F})$ 和 $v \in \mathcal{L}^{\mathrm{c}}(\mathrm{F};\mathrm{E})$，作为形式幂级数有 $\det(1 - tu \circ v) = \det(1 - tv \circ u)$ 。

**e)** 设 $v \in \mathcal{L}^{\mathrm{c}}(\mathrm{E})$ 。我们用 $\operatorname{Tr}(v)$ 表示 $\det(1 - tu)$ 中 t 的系数的相反数。若 K 的特征为零，则

$$
\det (1 - t u) = \exp \left(- \sum_ {m \geqslant 1} \frac {\operatorname{Tr} \left(u ^ {m}\right)}{m} t ^ {m}\right)
$$

作为形式幂级数成立。

## 解答

设 $a_n(v)$ 是习题 3 的主子式系数，$\rho_i(v)$ 是第 $i$ 行范数，置 $M_n(v)=\sup_{|J|=n}\prod_{i\in J}\rho_i(v)$，$M_0(v)=1$。没有足够多非零行时，相应乘积取零。

**a)** 由超度量不等式，$|a_n(v)|\le M_n(v)$。给定 $\eta>0$，除有限 $k$ 行外，行范数都 $\le\eta$，故对 $n\ge k$ 有 $M_n(v)\le\max(\|v\|,\eta)^k\eta^{n-k}$。任意选小 $\eta$，可知 $\limsup_n |a_n(v)|^{1/n}=0$，故收敛半径无穷。

**b)** 若 $u,v$ 的范数均 $\le M$，逐行替换、对行列式差用多线性及超度量不等式，得到
$$
|a_n(u)-a_n(v)|\le M^{n-1}\|u-v\|\qquad(n\ge1).
$$
因此每个系数都连续。

**c)** 对完备赋值扩域 $L$，可在任意 $x\in L$ 处代入。对不完备扩域，级数在其完备化中收敛；若 $x$ 在 $K$ 上代数，也可直接在完备的有限扩张 $K(x)$ 中求值。一般不完备扩域不能保证值仍在 $L$：取 $K=\mathbb Q_p$、$L=\mathbb Q_p(s)$ 赋 Gauss 范数，令 $v$ 的对角元为 $p^j$（$j\ge1$），则其行列式为 $d(t)=\prod_{j\ge1}(1-p^jt)$。若在 $s$ 处的值为有理函数 $P(s)/Q(s)$，Gauss 范数中的等式 $Q(s)d(s)=P(s)$ 逐系数给出同一形式恒等式。代入 $p^{-j}$ 会使非零多项式 $P$ 有无穷多个零点，矛盾。现证乘法式。用共同有限坐标投影 $P$ 截断 $u,v$ 的输出行，所得 $u_P,v_P$ 均取值于同一有限维空间 $PE$，且范数趋于原算子。有限维恒等式 $\det[(1+u_P)(1+v_P)]=\det(1+u_P)\det(1+v_P)$ 正是相应 Fredholm 行列式的恒等式：所有系数由 $PE$ 内的主子式给出。由 b)，三个行列式逐系数收敛。为在 $t=-1$ 取值，$u_P,v_P$ 的各行由原行范数控制，而和及乘积的第 $i$ 行由
$$
\max(\rho_i(u),\rho_i(v),\rho_i(u)\|v\|)
$$
控制，此界仍在有限集外趋零。因此 a) 的衰减对全体截断一致，允许交换级数求和与极限。这给出题中等式。

**d)** 分别用有限坐标集截断 $u:E\to F$ 与 $v:F\to E$ 的输出。其复合的 Fredholm 行列式分别化为这两个有限维空间间的矩阵行列式；有限维 Sylvester 恒等式 $\det(1-tUV)=\det(1-tVU)$ 可由对分块矩阵 $\begin{pmatrix}1&tU\\ V&1\end{pmatrix}$ 作两种消元得到。截断范数收敛，故由 b) 逐系数取极限即得。

**e)** 印本在算子的记号 $u,v$ 间有混用，令全过程使用同一 $v$。在有限维，形式计算给出
$$
\frac{d}{dt}\log\det(1-tv)
=-\operatorname{Tr}\!\left(v(1-tv)^{-1}\right)
=-\sum_{m\ge1}\operatorname{Tr}(v^m)t^{m-1}.
$$
特征零使形式积分、指数均合法，常数项为 $1$，故得题式。对有限输出行截断的算子可用相同公式。按 b)，迹作为线性系数的负值连续，且各固定幂在算子范数中收敛；形式指数的每一系数只取决于有限多个输入系数。因此取极限得一般式。

---
