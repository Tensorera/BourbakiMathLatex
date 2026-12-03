## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对每个非零实数 t，我们记 $s(t) = t/|t|$，并置 $s(0) = 0$（符号函数）。

若 E 是一个拓扑向量空间，$(x_{h})_{h\in\mathbf{Z}}$ 是 E 的元素的一个族，我们称通项为 $x_{h}$ 的级数在 E 中对称收敛到 $x\in E$，如果序列 $(s_{n})_{n\geqslant1}$（由

$$
s _ {n} = \sum_ {- n \leqslant h \leqslant n} x _ {h}
$$

所定义）在 E 中收敛到 $x$。

局部紧拓扑空间 X 上的概率测度是总质量为 1 的正测度。我们用 $\mathcal{P}(\mathrm{X})$ 表示 X 上概率测度所成的集合。

除另有说明外，G 表示一个局部紧交换拓扑群。

对每个整数 $k \geqslant 1$、E 中所有两两不同的元素 $x_1, \ldots, x_k$ 以及所有整数 $n_1, \ldots, n_k$，关系 $x_1^{n_1} \cdots x_k^{n_k} = e$ 蕴含 $x_1^{n_1} = \cdots = x_k^{n_k} = e$。我们称 E 是 Kronecker 集，如果 E 上每个绝对值为 1 的连续复值函数都是 G 的酉特征标在 E 上的一致极限。若 $q$ 是一个整数 $\geqslant 1$ 且 G = (Z/qZ) $^{\mathbf{N}}$，我们称 E 是 K $_q$ 型的，如果每个从 E 到单位的 $q$ 次根所成集合中的连续映射都在 E 上与 G 的一个酉特征标相一致。

**a)** 设 P 是一个紧 Kronecker 集。若 $\mu \in \mathcal{M}^1 (\mathrm{G})$ 集中在 P 上，我们有 $\| \mathcal{F}(\mu)\|_{\infty} = \| \mu \|$。由此推出：每个在 P 上连续的复函数都是某个元素 $f\in \mathrm{L}^{1}(\widehat{\mathrm{G}})$ 的 Fourier 变换的限制。

**b)** 设 $E \subset G$ 是一个有限独立集。设 f 是 E 上绝对值为 1 的一个复值函数。假设 $f(x)^{q} = 1$（当 $x \in E$ 的阶为 q 时）。函数 f 是 G 的酉特征标在 E 上的一致极限。（利用习题 13。）

**c)** 每个 Kronecker 集都是独立的，且只含无限阶的元素。

**d)** 每个 $K_{q}$ 型的集都是独立的。

**e)** 设 $k \geqslant 1$ 是整数，并设 $V_{1}, \ldots, V_{k}$ 是 G 的非空两两不相交的开子集。若 e 在 G 中的每个邻域都含一个无限阶的元素，则存在 $x_{i} \in V_{i}$（对 $1 \leqslant i \leqslant k$）使 $\{x_{1}, \ldots, x_{k}\}$ 是一个 Kronecker 集。若 $\mathrm{G} = (\mathbf{Z}/q\mathbf{Z})^{\mathbf{N}}$，则存在 $x_{i} \in V_{i}$ 使 $\{x_{1}, \ldots, x_{k}\}$ 是 $K_{q}$ 型的。

**f)** 设 $E \subset G$ 是一个紧独立集，$F = E \cup E^{-1}$。设 $\mu$ 是 G 上的一个有界弥散测度，集中在 F 上。则诸测度 $\mu^{n}$（$n \geqslant 0$）两两不相交，其中置 $\mu^{0} = \varepsilon_{e}$ 与 $\mu^{n} = \mu * \mu^{n-1}$（对 $n \geqslant 1$）。（证明：若 m < n，则由 $(x_{1}, \ldots, x_{n}) \in G^{n}$ 中使 $x_{1} \ldots x_{n} \in F^{m}$ 者所成的集对 $\mu \otimes \cdots \otimes \mu$ 是可忽略的。）由此推出：若 $\mu \geqslant 0$，则有 $\| \sum_{k=0}^{n} \alpha_{k} \mu^{k} \| = \sum_{k=0}^{n} |\alpha_{k}| \| \mu \|^{k}$（不论复数 $\alpha_{0}, \ldots, \alpha_{n}$ 如何）。

$g)$ 设 $r \geqslant 1$ 是整数。设 E $\subset$ G 是一个紧独立集，$\mu_1, \ldots, \mu_r$ 是 $\geqslant 0$ 的、质量为 1 的测度，集中在 E 的互不相交部分 E $_1, \ldots, \text{E}_r$ 上。设 $z_1, \ldots, z_r \in \mathbf{C}$ 满足 $|z_i| \leqslant 1$（对一切 $i$）。存在特征标 $\chi$（$\mathcal{M}^1(\text{G})$ 的）使 $\chi(\mu_i) = z_i$（对 $1 \leqslant i \leqslant r$）。（首先按 $f$ ) 中的推理证明：若 $(n_1, \ldots, n_r) \neq (m_1, \ldots, m_r)$，则测度 $\mu_1^{m_1} * \cdots * \mu_r^{m_r}$ 与 $\mu_1^{n_1} * \cdots * \mu_r^{n_r}$ 不相交。其次，假设 $|z_i| = 1$（对一切 $i$），证明 $\varepsilon_e + \overline{z}_1 \mu_1 + \cdots + \overline{z}_r \mu_r$ 的谱半径是 $r+1$，由此得到特征标 $\chi$（$\mathcal{M}^1(\text{G})$ 的）使 $\chi(\varepsilon_e + \overline{z}_1 \mu_1 + \cdots + \overline{z}_r \mu_r) = r+1$；这一特征标即回答了问题。一般情形，写 $z_i = \frac{1}{2}(z_i' + z_i'')$（其中 $|z_i'| = |z_i''| = 1$），并写 $\mu_i = \frac{1}{2}(\mu_i' + \mu_i'')$，其中 $\mu_1', \mu_1'', \ldots, \mu_r', \mu_r''$ 满足与 $\mu_1, \ldots, \mu_r$ 相同的假设。）

**h)** 设 $\mathcal{M}_{d}(\mathrm{E})$ 是集中在 E 上的弥散测度所成的 Banach 空间。范数 $\leqslant 1$ 的每个连续线性型（$\mathcal{M}_{d}(\mathrm{E})$ 上的）都可延拓为 $\mathcal{M}^{1}(\mathrm{G})$ 的一个特征标（利用 g)）。

## 解答

**a)** 写 $\mu=\theta|\mu|$。连续模一函数对该变差测度可在 $L^1$ 中逼近 $\bar\theta$：先用简单的有限值相位近似，再用正则性在互不相交的紧集上保留这些相位，Tietze 延拓实辐角后取指数。Kronecker 性质给出 $\|\widehat\mu\|_\infty\ge\|\mu\|$，反向由积分直接得到。限制算子 $T:L^1(\widehat G)\to C(P)$ 的伴随因而是等距嵌入。由 Hahn–Banach，单位球像的闭包含 $C(P)$ 单位球，逐次逼近（如每次把误差减半，并控制各次原像范数）给出 $T$ 满射。

**b)** 独立性使 $\langle E\rangle$ 是各点循环子群的直和。题给取值规定其一个离散特征标，它延拓到离散群 $G_d$；再用习题 13 得近似。

**c)** 若点阶有限，常模一函数在该点可取非相应单位根，矛盾。任何非平凡有限整系数关系也给出同样障碍，因为可对有限个点独立指定相位，再把实辐角连续延拓到 $E$。

**d)** 在有限个不同点上可用互不相交的闭开柱集指定任意 $q$ 次单位根并延至 $E$。若有关系 $\prod_i x_i^{n_i}=e$，每一种这样的取值代入都必须满足关系。让一个取原始 $q$ 次根其余取 $1$，得 $q\mid n_i$，进而 $x_i^{n_i}=e$。

**e)** 对每个非零整数关系，在 $\prod_i V_i$ 中其解集闭且内部空。确有某个 $n_i\ne0$，而其幂映射在任何开集上都不恒定，由单位邻域含无限阶元可知。Baire 定理排除全部可数个关系，得到独立且无限阶的点，用 b) 即为 Kronecker 集。在乘积群情形，先取每个 $V_i$ 中一基本柱集，取未受限制的 $k$ 个不同坐标 $j_i$，使 $x_i$ 在这组坐标上为第 $i$ 个单位向量。只用这些坐标的特征标就实现每一种指定取值。

**f)** 除零测集外，$n$ 个取自 $F$ 的点对应到 $E$ 的底点两两不同。忽略集的断面至多有限，由弥散性和 Fubini 判定。若其乘积属于 $F^m$，独立性强制右边出现每个底点，否则左边的指数 $\pm1$ 不可能给单位元。$m<n$ 矛盾。故 $|\mu^{*n}|(F^m)=0$，而 $\mu^{*m}$ 集中在 $F^m$，得到互相奇异。正测度时各卷积幂的质量为 $\|\mu\|^k$，全变差对互相奇异和可加。

**g)** 本小题须保留法文原书的弥散假定。对两组不同的重数，从一重数较大的 $E_i$ 选独立底点，则另一组表示不可能包含它们全部。用 f) 的论证得各混合卷积幂互相奇异。若 $|z_i|=1$，多项式展开给出 $(\delta_e+\sum_i\bar z_i\mu_i)^n$ 的范数为 $(r+1)^n$，故存在取值模为 $r+1$ 的特征标。常数项 $1$ 和三角不等式的等号迫使 $\bar z_i\chi(\mu_i)=1$。若 $|z_i|<1$，把它写为两个单位圆点的平均，并把每个弥散概率测度按质量一半分割成互不交的两部分，各归一化后应用模一情形。没有弥散假定时，取 $\mu_1=\delta_x$，其特征标取值总有模 $1$。

**h)** $\mathcal M^1(G)$ 的特征标空间紧。给定有限个 $\nu_j\in\mathcal M_d(E)$，用弥散正测度 $\rho=\sum_j|\nu_j|$ 同时控制它们。将密度 $d\nu_j/d\rho$ 用公用有限可测分割上的简单函数在 $L^1(\rho)$ 逼近。每个分割块上限制的 $\rho$ 归一化为 $\mu_i$，对这些 $\mu_i$ 用 g) 指定 $z_i=\ell(\mu_i)$。体积范数误差可任意小，故每个有限组的等式在紧特征标空间中可同时满足。由闭集的有限交性质得到一个满足所有等式的特征标。

---
