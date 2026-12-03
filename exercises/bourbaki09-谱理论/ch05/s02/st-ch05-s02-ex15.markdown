## 题面

在本节习题中，除非另有说明，G 表示赋有左哈尔测度的局部紧拓扑群，该测度记为 $\mu$。

令 Z 为 G 的中心 C 的子群，且 C/Z 是紧的；令 $\nu$ 为 G/Z 上的哈尔测度。令 $\pi$ 为 G 在复希尔伯特空间 E 中的不可约酉表示。记 $\chi$ 为 $\pi$ 的中心特征标在 Z 上的限制。

记 $f_{x,y}$ 为矩阵系数 $g \mapsto \langle x | \pi(g)y \rangle$，其中 $(x, y) \in \mathrm{E}^{2}$。令 $p \geqslant 1$ 为实数，令 $q$ 为 p 的共轭指数。

**a)** 令 $y \in \mathrm{E}$，使得矩阵系数 $f_{x,y}$ 属于 $\mathcal{L}_{\chi}^{p}(\mathrm{G})$。映射 $x \mapsto f_{x,y}$ 是从 $\pi$ 到 $\boldsymbol{\delta}_{\mathrm{G},\chi}^{(p)}$ 的连续 G-态射。

**b)** 令 $\varrho$ 为 G 在复希尔伯特空间 F 中的不可约酉表示，其中心特征标限制所得的 $\chi$ 定义在 $Z$ 上。假设 $p > 1$，且 $\pi$ 的矩阵系数属于 $\mathcal{L}_{\chi}^{p}(\mathrm{G})$，$\varrho$ 的矩阵系数属于 $\mathcal{L}_{\chi}^{q}(\mathrm{G})$。令 $x_0 \in \mathrm{E}$ 且 $y_0 \in \mathrm{F}$。对于每个 $x \in \mathrm{E}$，存在从 F 到 C 的连续线性泛函 $\ell_x$，使得

$$
\ell_ {x} (y) = \int_ {\mathrm{G/Z}} \overline {{\langle x _ {0} | \pi (g) x \rangle}} \langle y _ {0} | \varrho (g) y \rangle d \nu (g)
$$

对所有 $y \in \mathbf{F}$ 都成立。

**c)** 存在从 E 到 F 的连续线性映射 u，使得有 $\ell_{x}(y)=\langle u(x)\mid y\rangle$，对所有 $(x,y)\in\mathrm{E}\times\mathrm{F}$ 成立。

**d)** 有

$$
\int_ {\mathrm{G} / \mathrm{Z}} \overline {{\langle x | \pi (g) x ^ {\prime} \rangle}} \langle y | \varrho (g) y ^ {\prime} \rangle d \nu (g) = 0
$$

对 $(x,x^{\prime},y,y^{\prime})\in \mathrm{E}^{2}\times \mathrm{F}^{2}$ 都成立。

**e)** 假设 p = 1。$\pi$ 的矩阵系数与 $\varrho$ 的矩阵系数正交。

## 解答

采用题中内积第二变量线性的约定。对应中心特征标 $\chi$ 的函数，以其模在 $G/Z$ 上的 $L^p$ 范数度量。

**(a)** 固定 $y$ 并假设所有 $f_{x,y}$ 都在所述 $L^p_\chi$ 中。由 $|\langle x,\pi(g)y\rangle|\le\|x\|\|y\|$，$x$ 收敛时系数在 $G$ 上一致收敛。若它们同时在 $L^p_\chi$ 中收敛，取一个在商上几乎处处收敛的子列（可对系数差的模应用通常的 $L^p$ 子列论证），则 $L^p$ 极限必为相应矩阵系数。故由闭图定理，这个共轭线性映射是连续的。公式
$$
f_{x,y}(g^{-1}h)=f_{\pi(g)x,y}(h)
$$
说明它实际与左平移交织；换作 $\bar E$ 便是线性的左平移态射。与右平移交织的线性映射则是固定 $x$ 的 $y\mapsto f_{x,y}$，并有 $f_{x,y}(hg)=f_{x,\pi(g)y}(h)$。题面固定第二变量却写成线性的右平移态射，混淆了两个版本。若使用给右作用加模因子的约定，则这个未加权的右平移等式仍成立，只是标准化的右作用需相应乘上该因子。

**(b)、(c)** 对固定 $x_0,y_0$，由同一闭图论证，线性映射 $x\mapsto f^\pi_{x_0,x}$ 到 $L^p_\chi$ 和 $y\mapsto f^\varrho_{y_0,y}$ 到 $L^q_\chi$ 都有界。若 $q=\infty$，直接用酉性给出一致界。积分中的中心特征标相消，故被积函数在 $G/Z$ 上良定义。由 Hölder，
$$
|\ell_x(y)|\le C\|x\|\|y\|.
$$
这给出所需的线性形式；Riesz 表示得 $\ell_x(y)=\langle Ux,y\rangle$，其中 $U:E\to F$ 线性且有界。

**(d)、(e)** 此处需加 $\pi$ 与 $\varrho$ 不等价。否则平凡群上的两个平凡表示与非零向量给出积分非零。证明修正版时，记积分为 $B(x,y)=\langle Ux,y\rangle$。同时将 $x,y$ 替换为 $\pi(h)x,\varrho(h)y$，被积函数右移 $h$，故得到 $B(\pi(h)x,\varrho(h)y)=m(h)B(x,y)$，其中 $m(h)>0$ 是相应右换元的 Haar 模因子。在单模群上它恒为 $1$。一般情形亦有
$$
\varrho(h)^*U\pi(h)=m(h)U.
$$
对两边取算子范数可知若某 $m(h)\ne1$ 则 $U=0$。若所有因子均为一，则 $U$ 是交织算子，不等价的不可约表示之间由 Schur 引理仍有 $U=0$。因 $x_0,y_0$ 任取，得到要求的全部系数正交。$p=1$ 时用 $q=\infty$ 的 Hölder 估计，另一表示的矩阵系数本就有界，证明不变。

---
