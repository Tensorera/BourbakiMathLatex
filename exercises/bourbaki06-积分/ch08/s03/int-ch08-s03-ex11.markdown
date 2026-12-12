## 题面

设 G 为局部紧群；在 $\mathcal{M}^{1}(G)$ 上，用 $\mathcal{T}_{\mathrm{I}}$ 表示拓扑 $\sigma(\mathcal{M}^{1}(G), \overline{\mathcal{K}(G)})$ ，用 $\mathcal{T}_{\mathrm{III}}$ 表示拓扑 $\sigma(\mathcal{M}^{1}(G), \mathcal{C}^{\infty}(G))$ ，并用 $\mathcal{M}_{\mathrm{I}}$ 、$\mathcal{M}_{\mathrm{III}}$ 分别表示空间 $\mathcal{M}^{1}(G)$ 赋有 $\mathcal{T}_{\mathrm{I}}$ 与 $\mathcal{T}_{\mathrm{III}}$ 后所得的空间。

**a)** 设 A 是 $\mathcal{M}_{\mathrm{I}}$ 的一个有界子集，B 是 $\mathcal{M}_{\mathrm{III}}$ 的一个相对紧子集。证明 $\mathrm{A} \times \mathrm{B}$ 上映射 $(\mu, \nu) \mapsto \mu * \nu$ （$\mathcal{M}_{\mathrm{I}} \times \mathcal{M}_{\mathrm{III}}$ 到 $\mathcal{M}_{\mathrm{I}}$ 中的）的限制是连续的（利用 Exer. 10，以化归为估计积分 $\iint f(st) d\mu(s) d\nu(t)$ ，当 $f(st) = \sum_{i} u_{i}(s)v_{i}(t)$ 、其中 $u_{i}$ 与 $v_{i}$ 属于 $\mathcal{K}(\mathrm{G})$ 时）。

**b)** 给出一个 G 为紧（从而 $T_{I} = T_{III}$ ）的例子，表明 $(\mu, \nu) \mapsto \mu * \nu$ 作为 $M_{I} \times M_{III}$ 到 $M_{I}$ 中的映射，既不关于 $M_{I}$ 的相对紧子集亚连续，也不关于 $M_{III}$ 的相对紧子集亚连续 (cf. Exer. 6)。

**c)** 设 $A, B$ 为 $\mathcal{M}_{\mathrm{III}}$ 的两个相对紧子集。证明 $A \times B$ 上映射 $(\mu, \nu) \mapsto \mu * \nu$ （$\mathcal{M}_{\mathrm{III}} \times \mathcal{M}_{\mathrm{III}}$ 到 $\mathcal{M}_{\mathrm{III}}$ 中的）的限制是连续的（方法同 a)）。

**d)** 用 E 表示由 G 的开子集的特征函数的线性组合构成的 $\mathbf{R}^{\mathrm{G}}$ 的子空间，用 $\mathcal{T}_{\mathrm{IV}}$ 表示拓扑 $\sigma(\mathcal{M}^{1}(\mathrm{G}),\mathrm{E})$ ，并用 $\mathcal{M}_{\mathrm{IV}}$ 表示空间 $\mathcal{M}^{1}(\mathrm{G})$ 赋有 $\mathcal{T}_{\mathrm{IV}}$ 后所得的空间。回忆一下，$\mathcal{T}_{\mathrm{III}}$ 与 $\mathcal{T}_{\mathrm{IV}}$ 在由正测度组成的 $\mathcal{M}^{1}(\mathrm{G})$ 的有界子集上诱导的拓扑一般是不相同的 (Ch. V, §5, Exer. 16 c))。再回忆一下，$\mathcal{M}_{\mathrm{IV}}$ 的紧子集与 Banach 空间 $\mathcal{M}^{1}(\mathrm{G})$ 赋弱化拓扑 $\sigma(\mathcal{M}^{1}(\mathrm{G}),(\mathcal{M}^{1}(\mathrm{G}))'$ 时 $\mathcal{M}^{1}(\mathrm{G})$ 的紧子集相同 (Ch. VI, §2, Exer. 12)。证明：若 A、B 是 $\mathcal{M}_{\mathrm{IV}}$ 的两个相对紧子集，则映射 $(\mu,\nu)\mapsto\mu*\nu$ （$\mathcal{M}_{\mathrm{IV}}\times\mathcal{M}_{\mathrm{IV}}$ 到 $\mathcal{M}_{\mathrm{IV}}$ 中的）在 A × B 上的限制是连续的。（只限于 A 与 B 是紧的情形，并且先证明这时 A × B 在上述映射下的像对 $\sigma(\mathcal{M}^{1}(\mathrm{G}),(\mathcal{M}^{1}(\mathrm{G}))'$ 是紧的；为此，应用 Eberlein 定理与 Šmulian 定理 (TVS, IV, §5, No. 3)，从而化归为证明：若 $(\mu_{n})$ 、$(\nu_{n})$ 是在 $\mathcal{M}_{\mathrm{IV}}$ 中收敛于 0 的两个序列，则序列 $(\mu_{n}*\nu_{n})$ 亦然；利用 Ch. V, §5 的 Prop. 12 与 Exer. 15。最后，为证 $(\mu,\nu)\mapsto\mu*\nu$ 对 $\mathcal{T}_{\mathrm{IV}}$ 连续，利用 c) 以及 $\mathcal{T}_{\mathrm{III}}$ 比 $\mathcal{T}_{\mathrm{IV}}$ 粗这一事实。）

**e)** 取 $\mathbf{G} = \mathbf{R}^2$ ；设 $a, b$ 是 $\mathbf{G}$ 在 $\mathbf{R}$ 上的标准基的向量，$\rho_n$ 是区间 $\mathbf{I} = [0, \pi]$ （$\mathbf{R}$ 中的）上以函数 $\sin(2^n x)$ 为密度（关于 Lebesgue 测度）的测度，$\mu_n$ 是测度 $\rho_n \otimes \varepsilon_0$ （$\mathbf{R} \times \mathbf{R}$ 上的）；另一方面，设 $\nu_n = \varepsilon_{b/2^n} - \varepsilon_0$ （$\mathbf{G}$ 上的）。证明序列 $(\mu_n)$ 在 $\mathcal{M}_{\mathrm{IV}}$ 中趋于 0，序列 $(\nu_n)$ 在 $\mathcal{M}_{\mathrm{III}}$ 中趋于 0，但序列 $(\mu_n * \nu_n)$ 在 $\mathcal{M}_{\mathrm{IV}}$ 中不趋于 0 (cf. Ch. V, §5, Exer. 16)。

**f)** 给出一个 G 为紧且 $(\mu,\nu)\mapsto\mu*\nu$ 作为 $M_{IV}\times M_{IV}$ 到 $M_{IV}$ 中的映射不关于 $M_{IV}$ 的紧子集亚连续的例子（方法同 Exer. 6，注意对给定的 $f\in E$ ，存在紧子集 $H\subset M_{IV}$ 使得函数 $t\mapsto\int f(st)d\mu(s)$ （其中 $\mu$ 取遍 H）所成的集合在 R 上有有限秩）。

## 解答

**a)** $\mathcal T_{\mathrm I}$ 有界性与一致有界原理给 $A$ 范数有界。由第 10 题，$B$ 范数有界且挤压。给定 $f\in C_0(G)$，可由 $C_c(G)$ 一致近似，误差的卷积积分由 $\|\mu\|\|\nu\|$ 一致控制，故设 $f$ 紧支承。取 $\psi\in C_c(G)$，$0\le\psi\le1$，在挤压条件的紧集 $L$ 上为 $1$，先将 $f(st)$ 换为 $\psi(t)f(st)$，误差的积分至多为 $\|f\|_\infty\|\mu\|\,|\nu|(G\setminus L)$。余下核具有紧支集，可以一致近似为有限个 $u(s)v(t)$ 之和，其中 $u,v\in C_c(G)$。每项积分是 $\mu(u)\nu(v)$，连续。逐次令误差趋零，得到所求。

**b)** 取 $G=\mathbb R/2\pi\mathbb Z$，以 $m$ 表示规范化 Haar 测度，令 $H=\{0,\lambda_n:n\ge1\}$，$\lambda_n(ds)=\cos(ns)\,dm(s)$。由 Riemann–Lebesgue 引理，$\lambda_n\to0$，所以 $H$ 对 $\mathcal T_{\mathrm I}=\mathcal T_{\mathrm{III}}$ 紧。取 $f(t)=\sum_{n\ge1}2^{-n}\cos(nt)$，此和一致收敛，且
$$
t\longmapsto\int f(s+t)\,d\lambda_n(s)=2^{-n-1}\cos(nt).
$$
若对第一个变量的紧集 $H$ 亚连续，则存在由有限个测试函数刻画的第二变量零邻域，使所有 $\lambda_n*\nu$ 在 $f$ 上的评价绝对值一致小于一。消灭这些有限测试的 $\nu$ 可任意数乘而仍在该邻域，因此每个 $\cos(nt)$ 的积分泛函都必须落在有限个测试泛函的张成中。这与无限秩矛盾。交换群中两因子对称，也排除了关于第二变量的亚连续性。

**c)** 两族均范数有界且挤压。对 $f\in C^b(G)$，取 $\phi,\psi\in C_c(G)$ 在相应挤压紧集上为 $1$ 且值域在 $[0,1]$，则 $f(st)-\phi(s)\psi(t)f(st)$ 对 $A\times B$ 的积分一致小。截断后的紧支承连续核仍可用分离变量核一致近似，故同 **a)**。

**d)** 取 $A,B$ 的 $\mathcal T_{\mathrm{IV}}$ 紧闭包。由题给的紧集等价性与紧空间到 Hausdorff 空间的连续双射，在这些紧集上 $\mathcal T_{\mathrm{IV}}$ 及 Banach 弱拓扑相同。先证明若 $\mu_n\to\mu$、$\nu_n\to\nu$ 为 Banach 弱收敛序列，则 $\mu_n*\nu_n$ 在 $\mathcal T_{\mathrm{IV}}$ 下收敛到 $\mu*\nu$。

取有限正测度 $\lambda,\rho$ 分别支配第一、第二列及其极限，例如取它们的变差乘以正的可和权重后求和。相应的 $L^1(\lambda),L^1(\rho)$ 等距嵌于测度 Banach 空间，由 Hahn–Banach，各列的密度在相应的 $L^1$ 中弱收敛。由 V §5 的弱紧判据，其变差密度范数有界且一致绝对连续，因此各族截去绝对值大于 $M$ 的密度部分所得 $L^1$ 误差随 $M\to\infty$ 一致趋零。可见所有乘积变差密度也对 $\lambda\otimes\rho$ 一致绝对连续：先截去两个因子的尾部，误差各被尾部范数与另一因子的范数上界之积控制，余项的密度至多 $M^2$。

给开集 $U$，核 $1_U(st)$ 是乘积空间上的有界 Borel 函数，可在 $\lambda\otimes\rho$ 的 $L^1$ 中用紧支承连续函数近似，且可把近似函数截到 $[0,1]$。由上述一致绝对连续性，近似误差对所有这些乘积测度一致小。紧支承连续核可由有限分离变量和一致近似，故对两列的积分收敛到对 $\mu\otimes\nu$ 的积分。于是得到对 $1_U$ 的收敛，也即所求的 $\mathcal T_{\mathrm{IV}}$ 序列收敛。这里乘积密度可先对分离变量连续核验证，再按 Radon 测度的唯一性推广。

序列连同其极限是 $\mathcal T_{\mathrm{IV}}$ 紧的，因而也是 Banach 弱紧，且两拓扑在其上相同。所以前述卷积序列也 Banach 弱收敛。现在 $A,B$ 弱紧，由 Eberlein–Šmulian，每列 $A\times B$ 中的点有两坐标都弱收敛的共同子列，故卷积的像弱序列紧，从而 Banach 弱紧，也就 $\mathcal T_{\mathrm{IV}}$ 紧。在这个像上，$\mathcal T_{\mathrm{IV}}$ 与较粗的 $\mathcal T_{\mathrm{III}}$ 相同。应用 **c)** 即得 $A\times B$ 上的联合连续性。

**e)** 对任一开集 $U\subset\mathbb R^2$，$\mu_n(U)$ 是 $\sin(2^nx)$ 对 $L^1([0,\pi])$ 测试 $1_U(x,0)$ 的积分，由 Riemann–Lebesgue 趋零。故 $\mu_n\to0$ 于 $\mathcal T_{\mathrm{IV}}$，而 $\nu_n\to0$ 于 $\mathcal T_{\mathrm{III}}$ 由连续性立即得到。选两两不交且避开零点的开区间 $J_n$，其中 $2^{-n}\in J_n$。令
$$
W=\bigcup_{n\ge1}\{x:\sin(2^nx)>0\}\times J_n.
$$
它是开集。$\mu_n*\nu_n$ 评价在 $W$ 上等于 $\int_0^\pi\max(0,\sin(2^nx))\,dx=1$，因为移至高度 $2^{-n}$ 的一项只遇 $J_n$，高度零的一项不遇 $W$。

**f)** 仍取 **b)** 的圆周和 $H$。Riemann–Lebesgue 对所有开集的示性函数适用，故 $\lambda_n\to0$ 于 $\mathcal T_{\mathrm{IV}}$，所以 $H$ 也在此拓扑下紧。取 $f=1_{(0,a)}$，其中 $0<a<2\pi$ 且 $a/(2\pi)$ 无理。则 $\int f(s+t)\,d\lambda_n(s)$ 是非零的第 $n$ 次正弦与余弦的线性组合，因为 $e^{ina}\ne1$，所以这族函数无限秩。按 **b)** 的消灭有限测试与数乘论证，卷积也不可能关于 $H$ 亚连续。提示中的秩应为无限。

---
