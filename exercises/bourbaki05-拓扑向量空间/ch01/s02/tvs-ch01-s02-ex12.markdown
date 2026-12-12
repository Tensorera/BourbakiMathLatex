## 题面

设 K 是一个局部紧的赋值除环，其绝对值是非离散且超度量的。我们把 K 上左向量空间 E 上满足超度量不等式 (II, 第 2 页) 的范数称为超范数。

**a)** 设 E 是 K 上的一个有限维左向量空间，$\alpha$ 是 E 上的一个超范数，H 是 E 中由方程 $\langle x, a^{*} \rangle = 0$ 给出的一个超平面。证明：存在一点 $x_{0} \in E$，函数 $x \mapsto |\langle x, a^{*} \rangle| / \alpha(x)$ 在 $E \setminus \{0\}$ 上于该点达到其上确界；证明此时

$$
\alpha (x) = \sup \left(\alpha \left(x - \frac {\langle x , a ^ {*} \rangle}{\langle x _ {0} , a ^ {*} \rangle} x _ {0}\right), \frac {| \langle x , a ^ {*} \rangle |}{| \langle x _ {0} , a ^ {*} \rangle |} \alpha (x _ {0})\right).
$$

由此推出：存在 E 的一个基 $(a_{i})$ 以及一个实数的族 $(r_i)$（均 $>0$），使得对所有 $x = \sum_{i} \xi_{i} a_{i}$，有 $\alpha(x) = \sup_{i} (r_{i} |\xi_{i}|)$。我们称 $\alpha$ 关于基 $(a_{i})$ 具有标准形式。

**b)** 设 $\alpha^{*}$ 是 E 的对偶 E* 上由 $\alpha$ 通过下式典范地确定的范数

$$
\alpha^ {*} (x ^ {*}) = \sup _ {x \neq 0} | \langle x, x ^ {*} \rangle | / \alpha (x);
$$

它是一个超范数。证明：对所有 $x_0 \neq 0$（在 $\mathbf{E}$ 中），存在 $x_0^* \in \mathbf{E}^*$，使得 $\alpha(x_0) = |\langle x_0, x_0^* \rangle| / \alpha^*(x_0^*)$。

**c)** 设 $\alpha, \beta$ 是 E 上任意两个超范数。证明：存在 E 的一个基，使 $\alpha$ 与 $\beta$ 关于该基都具有标准形式（考察一点 $x_0 \in \mathrm{E} \setminus \{0\}$，$\alpha / \beta$ 在该点达到其最大值；然后利用 $b$），并对 $\dim \mathrm{E}$ 施行归纳法）。

$d)$ 把 $\mathfrak{N}_0(\mathrm{E})$（$\mathrm{E}$ 上全体超范数所成的集）视为 $\mathfrak{N}(\mathrm{E})$（习题 10）的子空间。证明 $\mathfrak{N}_0(\mathrm{E})$ 在 $\mathfrak{N}(\mathrm{E})$ 中是闭的。设 $\alpha_0$ 是 $\mathfrak{N}_0(\mathrm{E})$ 的一个元素；对每个 $\alpha \in \mathfrak{N}_0(\mathrm{E})$ 以及 $0 \leqslant t \leqslant 1$，用 $\mathrm{P}_{\alpha}(t)$ 表示诸 $\beta \in \mathfrak{N}_0(\mathrm{E})$（满足 $\beta(x) \leqslant \alpha_0(x)^{1 - t}\alpha(x)^t$，对所有 $x \in \mathrm{E}$）组成的集。证明 $\mathrm{P}_{\alpha}(t)$ 非空，且 $\pi_t^\alpha = \sup \mathrm{P}_{\alpha}(t)$ 是一个超范数。此外，映射 $(t, \alpha) \mapsto \pi_t^\alpha$（$[0, 1] \times \mathfrak{N}_0(E)$ 到 $\mathfrak{N}_0(E)$ 中的）是连续的，且满足 $\pi_0^\alpha = \alpha_0$ 与 $\pi_1^\alpha = \alpha$（利用 $c$）。

\* **e)** 设 A 是 K 的绝对值的环，m 是其极大理想，使得 $k = A/m$ 是一个含 q 个元素的有限域 (CA, VI, § 5, No. 1, prop. 2)。对 E 上每个超范数 $\alpha$，记 $X_{\alpha}$ 为 $\log \alpha(x)$（$x \in E \setminus \{0\}$）的值集在到商群 $\mathbf{R}/(\mathbf{Z}, \log q)$ 中的典范映射下的像；它是一个至多含 $n = \dim E$ 个元素的有限集（利用 a)）；这些元素的个数记作 $r(\alpha)$，称为 $\alpha$ 的秩。证明 r 是 $\mathfrak{N}_{0}(E)$ 到 N 中的一个下半连续映射，且集 $\mathfrak{N}_{0}'(E)$（由诸 $\alpha$（$r(\alpha) = n$）所组成）在 $\mathfrak{N}_{0}(E)$ 中是开的且处处稠密（利用 a) 与 c)）。

**f)** 设 $r(\alpha) = n$；设 $(a_i)$ 是 E 的一个基，$\alpha$ 关于它具有标准形式；证明：存在 $\alpha$ 在 $\mathfrak{N}_0'(\mathrm{E})$ 中的一个邻域 V，使得每个 $\beta \in V$ 都具有关于 $(a_i)(\text{使用 } b)$ 的标准形式；由此推出，存在邻域 $W \subset V$（$\alpha$ 的），它同胚于 $R^n$ 中的一个开集。

$g)$ 对 E 的每个基 $(a_i)$，证明：超范数 $\alpha$（具有关于 $(a_i)$ 的标准形式）所成的集在 $\mathfrak{N}_0^{\prime}(\mathrm{E})$ 中是闭的。由此推出：若 $\alpha \in \mathfrak{N}_0^{\prime}(\mathrm{E})$ 具有关于 $(a_i)$ 的标准形式，则含 $\alpha$ 的连通分支（$\mathfrak{N}_0^{\prime}(\mathrm{E})$ 中的）的所有元素亦然。

## 解答

设 $|\varpi|<1$ 为值群的生成元的模。有限维空间的标准范数存在紧基本环带，每个非零向量有标量倍数落在其中，论证见习题 10。

**a)** 连续的比值 $|f(x)|/\alpha(x)$ 在紧环带上取最大值，故在非零空间中于某个 $x_0$ 取到最大值。设 $s=f(x)f(x_0)^{-1}$。最大性给 $|s|\alpha(x_0)\le\alpha(x)$，从而 $\alpha(x-sx_0)\le\alpha(x)$；反向由超度量三角不等式，得到题式。对 $\ker f$ 作维数归纳，添上 $x_0$ 得标准基。

**b)** 上确界定义保留对偶齐次性及超度量性，并由有限维范数等价知有限。非零线性型在某点非零，所以它是超范数。用 a) 的标准基写 $x_0=\sum\xi_i a_i$，取使 $r_i|\xi_i|$ 最大的坐标型 $f_i$，它的对偶范数为 $1/r_i$，遂得等号。

**c)** 在紧环带取 $\alpha/\beta$ 的最大点 $x_0$，最大值记为 $M$，并取 b) 中对 $\alpha$ 在此点等号的 $f$。于是
$$
|f(x)|/\beta(x)\le M\alpha^*(f)=|f(x_0)|/\beta(x_0).
$$
a) 因而对同一个 $x_0,f$ 分别适用于两范数。它们都分解为 $\ker f$ 上的范数与 $Kx_0$ 上的范数的最大值。归纳即得共用标准基。

**d)** 超度量不等式在逐点极限下保留，故相对闭。在 $\alpha_0,\alpha$ 的同一标准基上，令权重为 $w_i=\alpha_0(a_i)^{1-t}\alpha(a_i)^t$。则 $\max_i w_i|\xi_i|\le\alpha_0(x)^{1-t}\alpha(x)^t$。任何题定的 $\beta$ 在基向量上都不超过这些权重，用超度量性即知它逐点不超过此最大范数。因此这个最大范数恰是所求上确界。

为证连续，不必连续选择标准基。在任一固定标准环带内，靠近 $\alpha$ 的 $\alpha'$ 与 $\alpha$ 的比值一致趋于 $1$，其对全空间非零点同样成立（比值零次齐次）。对 $t'\to t$，相应的 $\alpha_0^{1-t'}(\alpha')^{t'}$ 与 $\alpha_0^{1-t}\alpha^t$ 之比也在环带一致趋于 $1$，因为各范数在那里一致远离零。被比较的正函数若逐点相差因子至多 $e^\varepsilon$，其下方所有超范数的上确界也相差至多该因子，由对整个集合伸缩可知。这样给出紧收敛连续性，并且两端显然是 $\alpha_0,\alpha$。

**e)** 取通常归一化 $|\varpi|=q^{-1}$。若原绝对值没有这样归一化，所用商群应是 $\mathbf R/\log|\varpi|\mathbf Z$。a) 表明非零取值的对数模值群恰由有限个基权重给出。若 $\alpha$ 有 $r$ 个不同值类，分别固定实现它们的非零向量；在足够近的 $\beta$ 中这 $r$ 个类仍各异，得到下半连续。最大秩集因此开；在标准基上把有限个正权重作任意小的独立扰动，使其对数两两不同模值群，得到稠密。

**f)** 对绝对值取值模群各不相同的基权重，这个性质在邻域内保留。于是在 $\beta$ 下，任意展开中所有非零项的范数两两不同；一个唯一最大项的超度量和范数等于该最大值，故同基仍为标准基。权重映射和它的逆（构造指定权重的最大范数）均连续。限制权重于一个小的开长方体，即得题示邻域。

**g)** 在固定基上，标准形式就是对每个 $x=\sum\xi_i a_i$ 有 $\alpha(x)=\max_i|\xi_i|\alpha(a_i)$，这是连续量的等式，其交相对闭。由 f) 又相对开，因此包含给定点的连通分支全在其中。

---
