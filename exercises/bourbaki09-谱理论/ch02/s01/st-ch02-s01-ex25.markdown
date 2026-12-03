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

我们用 $\mu_{G}$ 表示 G 上给定的 Haar 测度。设 $\mu$ 是 G 上的一个复测度。

**a)** $\mu$ 的 Fourier 变换的像是有限的，当且仅当 $\mu$ 是幂等测度的一个线性组合，即测度 $\nu$（满足 $\nu * \nu = \nu$）的线性组合。

**b)** $\mathcal{F}_{\mathrm{G}}(\mu)$ 的支集是有限的，当且仅当 $\mu$ 是测度 $\widehat{x}\mu_{G}$ 的一个有限线性组合（其中 $\widehat{x} \in \widehat{G}$）。

**c)** 我们用 $A_{\mu}$ 表示形如 $\widehat{x}\mu$（$\widehat{x}\in\widehat{G}$）的测度所成的集。$\nu\in A_{\mu}$ 中满足 $\nu(\mathrm{G})\neq0$ 的测度所成的集是有限的，当且仅当存在 G 的一个闭子群 H、一个有限集 K、特征标 $\widehat{x}_{k}$（对 $k\in K$）与复数 $t_{k}$（对 $k\in K$）使得

$$
\nu = \Bigl (\sum_ {k \in \mathrm{K}} t _ {k} \widehat {x} _ {k} \Bigr) i (\mu_ {\mathrm{H}})
$$

其中 i 表示 H 到 G 中的典范包含映射。

## 解答

这里 Fourier–Stieltjes 变换作用于有界测度。

**a)** 设值域为 $\{\lambda_1,\ldots,\lambda_r\}$。在有单位元的测度代数中用 Lagrange 多项式
$$
\nu_j=\prod_{\ell\ne j}\frac{\mu-\lambda_\ell\delta_e}{\lambda_j-\lambda_\ell}.
$$
其变换是 $\mathbf1_{\{\widehat\mu=\lambda_j\}}$，故由变换单射，$\nu_j$ 幂等且 $\mu=\sum_j\lambda_j\nu_j$。反之有限多个取 $0,1$ 的函数的线性组合只取有限值。

**b)** 若非零连续变换有有限支集，其中一个非零点是 $\widehat G$ 的孤立点，遂 $\widehat G$ 离散、$G$ 紧。紧情形，特征标乘 Haar 的变换只在该特征标处非零，故用有限 Fourier 反演得到精确等价。若 $G$ 非紧，则有限支集等同于 $\mu=0$；非零三角多项式乘 Haar 在此时没有有限变差。确实三角多项式几乎周期，若在某点非零，其相对稠密的近周期产生无穷多个互不相交的等质量邻域，在这些邻域上绝对值有正下界。

**c)** 右边印为 $\nu$，应是固定的 $\mu$。令 $D=\{\gamma:\gamma\mu=\mu\}=(\operatorname{supp}\mu)^\perp$，$H=D^\perp$。$\mu$ 可视为 $H$ 上测度，且轨道元素由 $\widehat G/D\simeq\widehat H$ 参数化。非零总质量恰对应 $\mu$ 在 $\widehat H$ 上的非零 Fourier 系数（允许取逆）。若这类元素有限且 $\mu\ne0$，由 b) 知 $H$ 紧且 $\mu$ 为所述形式。反过来，若 $\mu$ 在一个紧子群的 Haar 下是三角多项式，调制后的总质量只可能非零于有限个限制特征标，故只有有限个轨道元素。零测度平凡。

---
