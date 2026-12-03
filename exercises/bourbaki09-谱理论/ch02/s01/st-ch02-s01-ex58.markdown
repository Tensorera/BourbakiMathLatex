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

对每个非零实数 $\lambda$，我们用 $\mu_{\lambda}$ 表示 $\mathbf{R}$ 上的离散概率测度，它满足 $\mu_{\lambda}(\lambda) = \mu_{\lambda}(-\lambda) = \frac{1}{2}$。

我们取定 $\lambda \in ]0,1[$。

**a)** 我们置 $\nu_0 = \mu_1$ 与 $\nu_{n+1} = \mu_{\lambda^{n+1}} * \nu_n$（对每个整数 $n \geqslant 0$）。序列 $(\nu_n)_{n \in \mathbf{N}}$ 收敛到一个概率测度 $\nu_\lambda$（$\mathbf{R}$ 上的）。$\nu_\lambda$ 的特征函数是 $\mathbf{R}$ 上由下式定义的函数

$$
\varphi_ {\lambda} (x) = \prod_ {n = 0} ^ {+ \infty} \cos (\lambda^ {n} x).
$$

**b)** 测度 $\nu_{\lambda}$ 是 R 上唯一的总质量为 1 的正测度 $\nu$，使得

$$
\nu = \frac {1}{2} \ell_ {1} (\nu) + \frac {1}{2} \ell_ {2} (\nu),
$$

其中 $\ell_{1}$（相应地，$\ell_{2}$）是从 R 到 R 中的映射 $x \mapsto \lambda x - 1$（相应地，$x \mapsto \lambda x + 1$）。

**c)** 若测度 $\nu_{\lambda}$ 不是基底为 Lebesgue 测度的测度，则 $\nu_{\lambda}$ 关于 Lebesgue 测度是奇异的。（考察 $\nu_{\lambda}$ 关于 Lebesgue 测度的 Lebesgue 分解，参看 INT，V，§5，第 7 节，定理 3。）

**d)** 若 $0 < \lambda < \frac{1}{2}$，则测度 $\nu_{\lambda}$ 关于 Lebesgue 测度是奇异的。

**e)** 若 $\lambda = \frac{1}{2}$，则测度 $\nu_{\lambda}$ 等于 [-2, 2] 上的均匀测度。若 $\lambda > 1/2$，则 $\nu_{\lambda}$ 的支集是区间 $[-(1-\lambda)^{-1}, (1-\lambda)^{-1}]$。

**f)** Pisot 数是指这样的实代数整数 $x$：所有共轭数 $y \in \mathbf{C}$（$x$ 的、异于 $x$ 的）都满足 $|y| < 1$。若 $\lambda^{-1}$ 是一个 Pisot 数，则函数 $\varphi_{\lambda}$ 在无穷远处不趋于 0。特别地，测度 $\nu_{\lambda}$ 关于 Lebesgue 测度是奇异的。

**g)** 存在 $\lambda > 1/2$ 使得 $\nu_{\lambda}$ 关于 Lebesgue 测度是奇异的。

我们现在假设 $\varphi_{\lambda}$ 在无穷远处不趋于 0，并记 $\theta = 1 / \lambda$。对每个实数 $x$，记 $\langle x\rangle$ 为 $[0,1[$ 中满足 $x - \langle x\rangle \in \mathbf{Z}$ 的唯一实数。

**h)** 存在实数 $u \neq 0$，使得通项为 $\sin(u\theta^{n})^{2}$ 的级数收敛；且通项为 $\langle u\theta^{n}\rangle$ 的级数收敛。

**i)** 对每个 $n \in N$，设 $c_{n}$ 为满足 $|u\theta^{n} - c_{n}| \leqslant \frac{1}{2}$ 的整数。形式级数 $g(z) = \sum c_{n}z^{n}$ 是一个有理函数。（利用 A，IV，第 85 页，练习 1 中的判别法以及 Hadamard 不等式（EVT，V，第 37 页，推论 3），证明所出现的那些 Hankel 行列式趋于 0；再注意到这些行列式都是整数，由此得出结论。）

**j)** 存在整系数多项式 $f_1$ 与 $f_2$，使得 $g = f_1 / f_2$ 且 $f_2(0) = 1$。

**k)** 数 $\theta$ 是一个 Pisot 数（“Salem 定理”）。（注意 $f_{2}(\lambda)=0$，并且 $f_{2}$ 的其余根的模均 >1。）

## 解答

**a)** 设 $\epsilon_j$ 独立等概率取 $\pm1$。$\nu_n$ 是 $\sum_{j=0}^n\epsilon_j\lambda^j$ 的分布，且该和逐样本一致收敛。极限分布 $\nu_\lambda$ 为概率测度。取字符 $e^{ixy}$，独立性和有界收敛给题示乘积。

**b)** 由首项与尾项独立，$\nu_\lambda$ 满足等式。若 $\nu$ 也是不动点，则其特征函数满足 $\varphi(t)=\cos t\,\varphi(\lambda t)$。反复代入并用 $\varphi(\lambda^nt)\to\varphi(0)=1$，唯一性由特征函数确定概率测度而得。

**c)** 两个仿射映射保持绝对连续与奇异性，故 Lebesgue 分解的各部分分别是不动点。如果两部分都非零，分别归一化即产生两个不同的不动概率测度，违反 b)。

**d)** 前 $n$ 个符号固定后，余项在长度 $2\lambda^n/(1-\lambda)$ 的区间中。有 $2^n$ 个这样的区间覆盖支集，长度和趋零。

**e)** $\lambda=1/2$ 时，$[-2,2]$ 的归一化区间测度由 b) 的两个仿射像各覆盖一半，故满足不动式。若 $\lambda>1/2$，设 $L=(1-\lambda)^{-1}$，两个仿射映射把 $[-L,L]$ 的像覆盖整个区间。对每点递归取一支的逆像在该区间内，给出符号展开，且每个有限符号柱的概率为正。故该点的每个邻域有正质量，支集为全区间。

**f)** 需要排除 Pisot 数 $\theta=2$ 的情形（由 e)，其对应的均匀测度变换趋零）。设 $\theta=\lambda^{-1}>1$ 是其他 Pisot 数，取 $x_m=\pi\theta^m$。代数整数的幂迹是整数，其他共轭模小于 $1$，故 $\operatorname{dist}(\theta^j,\mathbf Z)$ 指数趋零（若没有其他共轭，此距离恒为零）。当 $j\ge0$，$\cos(\pi\theta^j)\ne0$，否则 $\theta^j$ 为非整半整数，与代数整性矛盾。当 $j<0$，若余弦为零则必须 $\theta^{-j}=2$。若 $\theta$ 非有理数，所有共轭的 $(-j)$ 次幂亦为 $2$，与 Pisot 条件矛盾；若为整数则只可能 $\theta=2$。因此双向无穷乘积 $\prod_{j\in\mathbf Z}|\cos(\pi\theta^j)|$ 严格正，因为两端偏离 $1$ 都可和。它是 $|\varphi_\lambda(x_m)|$ 的正下界。由 Riemann–Lebesgue 以及 c) 可知奇异。

**g)** 取黄金比 $\theta=(1+\sqrt5)/2$，其另一共轭为 $-1/\theta$，而 $\lambda=1/\theta>1/2$，由 f) 即得。

**h)** 取 $x_j\to+\infty$ 使 $|\varphi_\lambda(x_j)|\ge c>0$，写 $x_j=\pi u_j\theta^{m_j}$，$1\le u_j<\theta$。从 $-\log|\cos v|\ge\sin^2v/2$ 得
$$
\sum_{k=0}^{m_j}\sin^2(\pi u_j\theta^k)\le-2\log c.
$$
沿子列 $u_j\to u\in[1,\theta]$，对每个有限前段取极限得到 $\sum_k\sin^2(\pi u\theta^k)<\infty$，等价于 $\sum_k\operatorname{dist}(u\theta^k,\mathbf Z)^2<\infty$。这同时给出原题第一个结论（令其中的常数为 $\pi u$）以及 i) 所需的平方可和误差。原题的 $\sum_k\langle u\theta^k\rangle<\infty$ 一般不成立。以黄金比为例，若分数部分 $\varepsilon_k$ 趋零，则由 $\theta^2=\theta+1$，整数部分的同一递推误差最终为零，因而 $\varepsilon_{k+2}=\varepsilon_{k+1}+\varepsilon_k$ 最终成立。趋零解只能是交替符号的 $C(-1/\theta)^k$，周期内始终非负迫使 $C=0$，但非零 $u$ 的相邻两项不可能最终都是整数。

**i)** 用上述 $u$ 取最近整数 $c_k$。写 $c_k=u\theta^k+e_k$，则 $(e_k)\in\ell^2$。$N$ 阶 Hankel 行列式的第 $j$ 列（$0\le j<N$）是秩一部分的列加误差列，后者范数至多 $\varepsilon_j=(\sum_{k\ge j}|e_k|^2)^{1/2}\to0$，前者范数 $\le C\theta^{2N}$。按列展开时至多选一列秩一部分。对任意 $0<\eta<\theta^{-3}$，从某列起 $\varepsilon_j\le\eta$，故由 Hadamard 不等式，全部项之和模至多 $C_\eta (N+1)\theta^{2N}\eta^N\to0$。行列式为整数，故最终全为零。题给的 Hankel 有理性判据便给 $g\in\mathbf Q(z)$。

**j)** 有理性使序列的各次左移在 $\mathbf Q^{\mathbf N}$ 中张成有限维空间 $V$，也可从线性递推式看出。取有限个坐标使其对 $V$ 的联合评价单射。于是 $V$ 中的整数序列构成自由有限秩 $\mathbf Z$ 模，且左移保持它。该左移满足整系数首一特征多项式，给出 $c_k$ 的整系数递推，故 $g=f_1/f_2$，$f_1,f_2\in\mathbf Z[z]$，$f_2(0)=1$。

**k)** $g(z)=u/(1-\theta z)+\sum e_kz^k$，后项在单位圆内全纯，且沿任一径向至多 $O((1-r)^{-1/2})$，由 Cauchy–Schwarz 得。作为有理函数，后项故不能在单位圆上有极点。因此 $g$ 在闭单位圆内唯一的极点是 $\lambda=1/\theta$。由 j) 的递推对应首一整多项式，$\theta$ 是代数整数。在最简的有理分式中，其余共轭数的倒数必须也是分母根，且不能取消，故这些倒数的模均 $>1$。所以 $\theta$ 是 Pisot 数。

---
