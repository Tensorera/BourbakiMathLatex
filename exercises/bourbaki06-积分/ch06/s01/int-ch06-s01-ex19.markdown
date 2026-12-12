## 题面

设 f 是 T 到 F 中的标量本质 μ-可积映射。对每个 $z' \in F'$，用 $u_{\mathbf{f}}(\mathbf{z}')$ 表示 $L^{1}(\mu)$ 中由函数 $\langle f, z' \rangle$ 所确定的类。若对每个函数 $g \in L^{\infty}(\mu)$ 都有 $\int g f d\mu \in F$，则称 f 是标量良可积的。

**a)** 为使 $\mathbf{f}$ 是标量良可积的，必要且充分的是 $u_{\mathbf{f}}$ 对拓扑 $\sigma(\mathrm{F}',\mathrm{F})$ 与 $\sigma(\mathrm{L}^1,\mathrm{L}^\infty)$ 连续。当此条件成立时，在 $u_{\mathbf{f}}$ 之下，$\mathrm{F}'$ 的每个等度连续子集的像是 $\mathrm{L}^1$ 中的相对弱紧子集。特别地：$\alpha$ 对每个等度连续子集 $\mathrm{H}'$（$\mathrm{F}'$ 的）以及每个 $\varepsilon >0$，存在紧子集 $\mathrm{L}$（在 $\mathrm{T}$ 中），使 $\int_{\mathrm{T}-\mathrm{L}}|\langle\mathbf{f},\mathbf{z}'\rangle|d\mu\leqslant\varepsilon$ 对一切 $\mathbf{z}'\in\mathrm{H}'$ 成立；$\beta$ 对每个等度连续子集 $\mathrm{H}'$（$\mathrm{F}'$ 的）以及每个 $\varepsilon>0$，存在 $\eta>0$，使得对每个开集 $\mathrm{U}\subset\mathrm{T}$（测度 $\mu(\mathrm{U})\leqslant\eta$），都有 $\int_{\mathrm{U}}|\langle\mathbf{f},\mathbf{z}'\rangle|d\mu\leqslant\varepsilon$ 对一切 $\mathbf{z}'\in\mathrm{H}'$ 成立（第 V 章 §5，习题 15）。

**b)** 假设条件 $\alpha$ 与 $\beta$（$a$ 中的）都成立，此外还存在子空间 $\mathrm{H} \subset \mathrm{L}^{\infty}$，它对拓扑 $\sigma(\mathrm{L}^{\infty}, \mathrm{L}^{1})$ 稠密，使得对每个函数 $g \in \mathcal{L}^{\infty}$，只要其类属于 $\mathrm{H}$，就有 $\int g\mathbf{f}d\mu \in \mathrm{F}$。试证在这些条件下，若再假设 $\mathrm{F}$ 是拟完备的，则 $\mathbf{f}$ 是标量良可积的。（先化归到 $\mathrm{F}$（对其原拓扑）完备的情形，并注意 $\dot{g} \mapsto \int g\mathbf{f}d\mu$ 是 $\mathrm{L}^{\infty}$ 到 $\mathrm{F}'*$ 中的连续线性映射，其中 $\mathrm{L}^{\infty}$ 赋以拓扑 $\tau(\mathrm{L}^{\infty}, \mathrm{L}^{1})$，$\mathrm{F}'*$ 赋以在 $\mathrm{F}'$ 的等度连续子集上一致收敛的拓扑。）

**c)** 设 $\mathbf{f}$ 是标量良可积的。试证对每个 Cauchy 序列 $(\mathbf{z}_n')$（对拓扑 $\sigma(\mathrm{F}',\mathrm{F})$），序列 $(u_{\mathbf{f}}(\mathbf{z}_n'))$ 在 $\mathrm{L}^1$ 中强收敛（利用第 IV 章 §5 习题 25 c) 与第 V 章 §5 习题 16 b)）。由此推出：若 A 是 $\mathrm{L}^{\infty}$ 的单位球在映射 $\dot{g} \mapsto \int g\mathbf{f}d\mu$ 下的像，则每个 Cauchy 序列 $(\mathbf{z}_n')$（对拓扑 $\sigma(\mathrm{F}',\mathrm{F})$）都是对在 A 上一致收敛的拓扑的 Cauchy 序列。

$d)$ 由 $c)$ 推出：若 $\mathbf{f}$ 是标量良可积的，则 $u_{\mathbf{f}}$ 把 $\mathrm{F}'$ 的每个对 $\sigma (\mathrm{F}',\mathrm{F})$ 等度连续且可度量化的子集映为 $L^{1}$ 中的相对强紧集。特别地，若 F 是 Hausdorff 局部凸空间 G 的对偶 $G'$，F 赋以一个与 F 和 G 之间的对偶相容的拓扑，且 $G'$ 中存在可数的强稠密集，则 $u_{f}$ 把 $F' = G$ 的每个有界子集映为 $L^{1}$ 中相对强紧的集（把 G 嵌入其双对偶）。

## 解答

记 $u=u_f$、$I(g)=\int gf\,d\mu\in F'^*$。它们满足 $\langle I(g),z'\rangle=\langle g,u(z')\rangle$。

**a)** 弱到弱的连续恰表示每个 $g$ 所给的右边是由 $F$ 的元素定义的测试，即 $I(g)\in F$。在等度连续集 $H'$ 外取一个弱星紧极集，则其像相对弱紧。第 V 章 §5 习题 15 的弱紧性判据分别给出 $\alpha$ 的统一紧尾控制及 $\beta$ 的统一绝对连续性。

**b)** 对每个连续半范数 $p$，在单位极集 $B'$ 上，$\alpha,\beta$ 使 $u(B')$ 相对弱紧。此处所需的 $L^1$ 有界性也可直接得到：先用 $\alpha$ 缩到一个有限测度紧集，再用 $\beta$ 把该紧集的非原子部分分成有限个小测度片，用正则性得到对片的估计；有限个剩余大原子由逐点有界性控制。于是 $I$ 对 Mackey 拓扑连续到等度连续集上一致收敛拓扑。相对于同一对偶，弱稠密线性子空间也是 Mackey 稠密的。由于 $I(H)\subset F$，全部 $I(g)$ 均落在 $F$ 的完备化 $\widehat F$。

为由拟完备性得到实际的归属，令 $D=\{g:I(g)\in F\}$。$I$ 把 $L^\infty$ 的有界球 $R$ 映成 $\widehat F$ 中有界集（其每个半范数由相应 $u(B')$ 的 $L^1$ 有界性控制）。其子集 $I(R\cap D)$ 在 $F$ 中有界，故在 $\widehat F$ 中的闭凸包包含于 $F$，这是拟完备性。此凸包在 $\widehat F$ 中亦弱闭。$I$ 从弱星到 $\widehat F$ 的弱拓扑连续，故 $D\cap R$ 弱星闭。Krein–Šmulian 定理于是使线性子空间 $D$ 弱星闭；它含有稠密的 $H$，遂等于 $L^\infty$。

**c)** 弱 Cauchy 列 $z_n'$ 经 $u$ 成为 $L^1$ 中弱 Cauchy 列，由 $L^1$ 的弱序列完备性有弱极限。该列遂等度可积且一致控制紧尾。同时对每个 $t$，$\langle f(t),z_n'\rangle$ 收敛，所以在每个有限测度紧集上依测度 Cauchy。第 IV 章 §5 习题 25(c) 给出 $L^1$ 范数 Cauchy。最后
$$
\sup_{a\in A}|\langle a,z_n'-z_m'\rangle|=\|u(z_n')-u(z_m')\|_1\longrightarrow0.
$$

**d)** 在一个等度连续集上，若弱星一致结构可度量化，则它弱星预紧，因而每列都有弱星 Cauchy 子列；(c) 给出 $u$ 的像范数预紧，在完备的 $L^1$ 中即相对紧。这也覆盖弱星闭包可度量化的情形。特别地，对 $F=G'$，若 $G'_b$ 可分，将有界 $B\subset G$ 嵌入 $(G'_b)'$。由于 $G$ 中有界集定义 $G'_b$ 的半范数，$B$ 包含在这个对偶的一个弱星紧极集中。$G'_b$ 的可数稠密集使该极集弱星可度量化，故直接适用 (c)。

若“可度量化”只指子空间拓扑，可以用下述论证覆盖这层含义。事实上，对这里的 Radon 测度，任意等度连续集 $P$ 的像都范数相对紧。取连续半范数 $p$ 使 $P$ 被 $p$ 的单位极集包含，令 $Q:F\to F_p$ 为到赋范商的 Banach 完备化的映射，把 $P$ 看作 $F_p'$ 单位球的子集。给定 $\varepsilon>0$，由 (a) 选紧集 $K\subset T$，使 $\|u(z')1_{T\setminus K}\|_1\leq\varepsilon$ 对一切 $z'\in P$ 成立。

$K$ 上有限 Radon 测度的完备化是完美测度。对任意实值可测函数，Lusin 定理给出可列个紧集，其并具有满测度，且函数在每个紧集上连续。因此这些紧集的像的并是含于原函数像中的满测度 Borel 集。$Qf|_K$ 是 Pettis 可积的，因为任何有界标量权重 $h$ 的积分由 $QI(h1_K)$ 表示，其中 $h$ 在 $K$ 外延拓为零。由 Stegall 定理，$M=\{QI(1_A): A\subset K\text{ 可测}\}$ 在 $F_p$ 中范数相对紧。[Fremlin–Talagrand，§3](https://doi.org/10.1007/BF01214191)。

若 $0\leq h\leq1$ 为简单函数，则层集分解把 $QI(h1_K)$ 写成 $M$ 中元素的凸组合。一般的实值有界权重可用简单函数一致逼近，并用 (a) 对 $F_p'$ 单位球给出的 $\sup_{\|z'\|\leq1}\|u(z')\|_1<\infty$ 控制积分误差。再分正负部分，复情形另分实虚部，便知 $\{QI(h1_K):\|h\|_\infty\leq1\}$ 包含在有限个 $\overline{\operatorname{conv}}M$ 的和差中，因而范数预紧。$L^1$ 对偶公式
$$
\|(u(z'_1)-u(z'_2))1_K\|_1
=\sup_{\|h\|_\infty\leq1}|\langle QI(h1_K),z'_1-z'_2\rangle|
$$
给出截断后的 $u(P)$ 预紧性：用积分像的有限范数近似网将右边控制为有限个标量测试的最大值加任意小的误差，这些测试值组成有界的有限维集合。由一致紧尾估计得整个 $u(P)$ 预紧。

---
